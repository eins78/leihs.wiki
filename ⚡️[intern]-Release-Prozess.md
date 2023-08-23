# Ruby Release Process (Madek and Leihs)

## Process overview

It is decided when to create a new release in the biweekly planning meeting (product owner and devs). 

The meeting also decides which Github issues should go in the release. 

There are always two open release milestones in Github: next version, next next version. The Github issues are assigned to the next version by the PO (in coordination with the devs). 

Then the process goes as follows:

1) One of the devs is designated as the "release cook" for the current release
2) The release cook issues release candidate 1 (RC.1) and deploys it to STAGING 
3) PO/QA tests on staging
4) If showstoppers are detected -> fix and create next release candidate (go to 2)
5) If no problems are detected -> stable release

## Branches

- **`master`**
    - Head of development
    - Not necessarily releasable
    - CI: Auto-Deploy to `test`-Servers
    - No systematic/automatic merge-back from release branch!
- **`stable`**
    - last released version
- `zhdk/deploy`
    - relevant for operations! (might be auto-deployed)
    - usually up to date with `stable`

## Step by step recipe for the release cook 👩‍🍳

### Set env variables

__Before doing anything, set the needed env variables!__

Edit `./dev/release-env.sh`, then source it: 

```bash
source ./dev/release-env.sh
```

Listing for reference only: 

```bash
DEV_INITIALS=mfa
RELEASE_MAJOR_MINOR=99.9
RELEASE_PATCH=9
RELEASE_PRE='-RC.9' # or '' for stable release
VERSION_PREFIX='' # for madek its 'v' 

RELEASE_MAIN="${RELEASE_MAJOR_MINOR}.${RELEASE_PATCH}"
RELEASE="${RELEASE_MAIN}${RELEASE_PRE}"
RELEASE_NAME="${VERSION_PREFIX}${RELEASE}"
echo $RELEASE_MAIN
echo $RELEASE
echo $RELEASE_NAME
```

### Checkout the base version 

Never forget to __fetch__ before continuing! 

#### For RC.1

Given `HEAD` of `master` is releaseable:

```bash
git checkout origin/master 
git submodule update --recursive --force --init
```

(otherwise do whatever is needed to produce a releasable commit)

#### For RC > 1, stable, patch

Start from the existing release branch:

```bash
git checkout "origin/v/$RELEASE_MAJOR_MINOR-staging"
git submodule update --recursive --force --init
```

### Create the work branch

We start with a "personal branch", e.g. `uvb/v/6.8-staging` ("x.y-staging" is our convention to name a release branch).

```bash
git checkout -B ${DEV_INITIALS}/v/$RELEASE_MAJOR_MINOR-staging
```

### Create the release notes file

#### For RC.1

Create the release file `touch config/releases/${RELEASE}.md` (e.g. config/releases/6.8.0-RC.1.md): 

- Copy the file from the last release, keep and edit the top lines, e.g. like this:
  ```
  ---
  version_major: 6
  version_minor: 8
  version_patch: 0
  version_pre: RC.1
  ---
  ```
- Clear the old release notes and fill in the new ones. Use the following script to generate them from git log:
  - Leihs: `./dev/git-release-notes | pbcopy`
  - Madek: `./dev/release-notes | pbcopy`
- Then edit them for relevance and readability
  - Remove all "chore" stuff (or something like "update leihs-ui", "update shared-clj"). 
  - Prefix and order them by "fix: ", "feat: " and "chore: "

#### For RC>1

- Copy the release file from the last RC release and edit `version_pre`
- Clear the release notes and list only what was changed compared to the previous RC. 

#### For stable release

- Copy the release notes of RC.1 to `config/releases/${RELEASE}.md` (e.g. config/releases/6.8.0.md).
- Edit `version_pre` (`version_pre: null`)
- If RC>1 are present, then apply their increments manually (only if actually something new, not related to change already present in RC.1). 
- Delete the release notes of the release candidates.

### Commit and push

Add and commit "config/releases/${RELEASE}.md" and "./dev/release-env.sh"

```bash
git add .
git commit -m "release: ${VERSION_PREFIX}${RELEASE}"
RELEASE_REF="$(git log -n1 --format="%H" HEAD)"
git push -f origin "${RELEASE_REF}:refs/heads/${DEV_INITIALS}/v/$RELEASE_MAJOR_MINOR-staging"
```

### Push to v/x.y-staging and zhdk/staging

(`RELEASE_REF` must have been set! see above "Commit and push")

```bash
git push -f origin "${RELEASE_REF}:refs/heads/v/${RELEASE_MAJOR_MINOR}-staging"
git push -f origin "${RELEASE_REF}:refs/heads/zhdk/staging"
```

### Leihs: Deploy to `staging.leihs.zhdk.ch`

Run the respective job without DB-restore (quicker) from CI.

### Madek: Deploy to `staging.madek.zhdk.ch`

Run job from CI.

### Create a Pull Request (only for RC.1)

Helper script for Leihs:

```bash
open "https://github.com/leihs/leihs/compare/stable...v/${RELEASE_MAJOR_MINOR}-staging?expand=1"
```

Helper script for Madek:

```bash
open "https://github.com/Madek/Madek/compare/stable...v/${RELEASE_MAJOR_MINOR}-staging?expand=1"
```

### Build release artifact and create a release in Github

#### Leihs

```bash
open "https://github.com/leihs/leihs/releases/new?tag=${RELEASE_NAME}&prerelease=$(test -z $RELEASE_PRE || echo 1)&title=Leihs%20${RELEASE_NAME}&target=stable"
cat "config/releases/${RELEASE}.md" | pbcopy
# Save the draft!
cd deploy
bin/build-release-archive
cd ..
open "./deploy/tmp/release-builds/${RELEASE_NAME}/" 
# Upload to artifact to the release page on GH and save the draft!
```

Then upload `build-artefacts.tar.gz` to github release, paste notes and save as draft.

#### Madek

```bash
open "https://github.com/Madek/Madek/releases/new?tag=${RELEASE_NAME}&prerelease=$(test -z $RELEASE_PRE || echo 1)&title=Madek%20${RELEASE_NAME}&target=stable"
cat "config/releases/${RELEASE}.md" | pbcopy 
# Save the draft!
cd deploy
RELEASE=$RELEASE bin/archive-build
cd ..
open "./deploy/"
# Upload to artifact to the release page on GH and save the draft!
```

Then upload `madek.tar.gz` to github release, paste notes and save as draft

### Set release tags

(`RELEASE_REF` must have been set! see above "Commit and push")

#### Leihs

```bash
git tag --sign -f "${RELEASE_NAME}" -m "${RELEASE_NAME}" ${RELEASE_REF}
git push origin $RELEASE_NAME
./dev/git-tag-submodules "${RELEASE_NAME}"
```

Then publish the github release (tag already exists)

```bash
open "https://github.com/leihs/leihs/releases/"
```

#### Madek

```bash
git tag --sign -f "${RELEASE_NAME}" -m "${RELEASE_NAME}" ${RELEASE_REF}
git push origin $RELEASE_NAME
```

Tag submodules (only for stable release!)

```bash
./dev/git-tag-submodules "${RELEASE_NAME}"
```

Then publish the github release (tag already exists)

```bash
open "https://github.com/Madek/Madek/releases/"
```

### Leihs: Deploy to `staging.leihs.zhdk.ch`

Run job from CI.

### Madek: Deploy to `staging.madek.zhdk.ch`

Run job from CI.

### Only for stable release: Push to "stable" branches

Push to stable branches:

```bash
RELEASE_REF="$(git log -n1 --format="%H" HEAD)"
git push -f origin HEAD:refs/heads/v/$RELEASE_MAJOR_MINOR-stable
git push -f origin $RELEASE_REF:refs/heads/stable
```

#### Madek only: if desired push to `zhdk/deploy` for automatic deploy to PROD

Note: in Madek this will trigger a nightly prod deploy! So only do when this is intended.

```bash
git push -f origin $RELEASE_REF:refs/heads/zhdk/deploy
```

Cleanup (delete the work branches):

```bash
git push origin :refs/heads/v/$RELEASE_MAJOR_MINOR-staging
git push origin :refs/heads/$DEV_INITIALS/v/$RELEASE_MAJOR_MINOR-staging
```

### Only for stable release: Merge back to master

Always merge back to master so we have the correct release history there.

(`RELEASE_REF` must have been set! see above "Commit and push")

```bash
git checkout origin/master
git checkout -B ${DEV_INITIALS}/merge-$RELEASE_MAJOR_MINOR
git checkout ${RELEASE_REF} -- "config/releases/" "dev/release-env.sh"
git commit -m 'chore: sync release info'
git push origin -f HEAD:$DEV_INITIALS/merge-$RELEASE_MAJOR_MINOR
# wait for CI…
git push origin HEAD:master
git checkout origin/master
git branch -D ${DEV_INITIALS}/merge-$RELEASE_MAJOR_MINOR
git push origin :${DEV_INITIALS}/merge-$RELEASE_MAJOR_MINOR
```

### Announcement in Slack

Create message with following command...

Leihs
```bash
echo ":bellhop_bell: Leihs ${RELEASE_NAME} was released :rocket: https://github.com/leihs/leihs/releases/tag/${RELEASE_NAME} and deployed to https://staging.leihs.zhdk.ch"
```

Madek
```bash
echo ":bellhop_bell: Madek ${RELEASE_NAME} was released :rocket: https://github.com/Madek/Madek/releases/tag/${RELEASE_NAME} and deployed to https://staging.madek.zhdk.ch"
```

...and paste into the Slack channel "everybody-leihs" or "everybody-madek".

### Leihs, only for stable release: Update `leihs-server-inventory`

Checkout the repo to local machine if not done before: 

```bash
git clone https://github.com/zhdk/leihs-server-inventory
cd leihs-server-inventory
git submodule update --recursive --force --init
```

Make sure the env var `RELEASE_NAME` is set (e.g. "6.8.0") and execute the following command:

```bash
git fetch --all --recurse-submodules
git submodule update --recursive --force --init
git switch -C $DEV_INITIALS/leihs-release origin/master
cd leihs
git switch --detach --recurse-submodules $RELEASE_NAME
cd ..
git add leihs
git commit -m "Upgrade Leihs to ${RELEASE_NAME}"
git push --force
git push origin HEAD:master
```

#### Leihs only: if desired, push to `deploy` for automatic deploy to PROD (and STAGING) 

```
git push origin HEAD:deploy
```

### Leihs, only for stable release: Update `leihs-instance`

Checkout the repo to local machine if not done before: 

```bash
git clone https://github.com/leihs/leihs-instance
cd leihs-instance
git submodule update --recursive --force --init
```

Make sure the env var `RELEASE_NAME` is set (e.g. "6.8.0") and execute the following command:

```bash
git fetch --all --recurse-submodules
git submodule update --recursive --force --init
git switch -C $DEV_INITIALS/leihs-release origin/master
cd leihs
git switch --detach --recurse-submodules $RELEASE_NAME
cd ..
git add leihs
git commit -m "Upgrade Leihs to ${RELEASE_NAME}"
git push --force
git push origin HEAD:master
```

### Leihs, only for stable release: Update `demo.leihs.zhdk.ch`

Checkout the repo to local machine if not done before: 

```bash
git clone https://github.com/leihs/demo.leihs.zhdk.ch.git
cd demo.leihs.zhdk.ch
git submodule update --recursive --force --init
```

Make sure the env var `RELEASE_NAME` is set (e.g. "6.8.0") and execute the following command:

```bash
git fetch --all --recurse-submodules
git submodule update --recursive --force --init
git switch -C $DEV_INITIALS/leihs-release origin/master
cd leihs
git switch --detach --recurse-submodules $RELEASE_NAME
cd ..
git add leihs
git commit -m "Upgrade Leihs to ${RELEASE_NAME}"
git push --force
git push origin HEAD:master
```

### Leihs: Deploy to `demo.leihs.zhdk.ch`

Run job from CI.

### Madek, only for stable release: deploy to demo from cider

```bash
cd ../madek-instance; ./scripts/update_madek_latest "#{RELEASE_NAME}"; cd -
```
