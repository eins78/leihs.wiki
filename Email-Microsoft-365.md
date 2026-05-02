# Microsoft 365 Email Integration

> **Note**: This feature is not yet released. It is planned for an upcoming version of Leihs.
> See [Pull Request #2030](https://github.com/leihs/leihs/pull/2030) for details and progress.

## Overview

Leihs can send notification emails (reservation confirmations, reminders, etc.) through Microsoft 365 instead of traditional SMTP. This uses modern OAuth2 authentication via the Microsoft Graph API.

**Why use this instead of SMTP?**

Many organizations have disabled "legacy authentication" (basic username/password SMTP) in Microsoft 365 for security reasons. The Microsoft Graph API integration uses OAuth2, which:

- Works with modern security policies
- Doesn't require app passwords
- Automatically refreshes authentication tokens
- Supports shared mailboxes ([see appendix](#appendix-using-a-shared-mailbox-no-license-cost))

## Choose Your Authentication Method

Leihs supports two ways to authenticate with Microsoft 365. Choose the one that fits your organization:

| | Delegated OAuth | Client Credentials (RBAC) |
|---|---|---|
| **Best for** | Simple setups, small organizations | Enterprise environments with IT admin control |
| **Interactive login** | Yes — each mailbox signs in via browser | No — fully automated, no user interaction |
| **Permission control** | User consents to `Mail.Send` | Exchange admin restricts access per mailbox via PowerShell |
| **Leihs configuration** | Settings + Mailbox authorization per sender | Settings only (no per-mailbox setup) |
| **Requires** | Mailbox sign-in credentials | Exchange Online administrator access |
| **API permissions in Azure** | Delegated `Mail.Send` | None — permissions granted exclusively via Exchange RBAC |

**→ [Delegated OAuth](#prerequisites)**: Continue below — simpler setup, suitable for most organizations.

**→ [Client Credentials with Exchange RBAC](#client-credentials-with-exchange-rbac)**: Jump to the RBAC section — recommended for enterprise environments where IT controls which mailboxes the app can use.

## Prerequisites

Before you begin, ensure you have:

- **Microsoft 365 account** with access to the [Azure Portal](https://portal.azure.com) (you'll need to create an "App Registration")
- **Leihs admin access** to configure email settings
- **HTTPS**: Your Leihs instance must be accessible via HTTPS (required for OAuth)
- **A mailbox** to send from - either:
  - A regular licensed user mailbox, OR
  - A shared mailbox with sign-in enabled ([see appendix](#appendix-using-a-shared-mailbox-no-license-cost))

## Step 1: Register an App in Azure

Microsoft requires you to create an "App Registration" that represents Leihs. This tells Microsoft which application is requesting permission to send emails.

### 1.1 Open the Azure Portal

Go to [portal.azure.com](https://portal.azure.com) and sign in with your Microsoft 365 administrator account.

In the search bar at the top, type **"App registrations"** and select it from the results.

![Search for App Registrations](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-01-azure-search-app-reg.png)

### 1.2 Create a New Registration

Click **New registration** to create a new app.

![New Registration Button](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-02-app-reg-list.png)

### 1.3 Configure the App

Fill in the registration form:

- **Name**: Enter a descriptive name like `Leihs Email` or `Leihs Notifications`
- **Supported account types**: Select **"Accounts in this organizational directory only"** (single tenant) unless you have specific multi-tenant requirements
- **Redirect URI**:
  - Select **Web** from the dropdown
  - Enter: `https://YOUR-LEIHS-URL/admin/settings/smtp/ms365-callback`
    (Replace `YOUR-LEIHS-URL` with your actual Leihs domain, e.g., `https://leihs.example.com/admin/settings/smtp/ms365-callback`)

Click **Register**.

![App Registration Form](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-03-register-app-form.png)

### 1.4 Copy the Application IDs

After registration, you'll see the app's **Overview** page. Copy these two values - you'll need them later:

- **Application (client) ID** - identifies your app
- **Directory (tenant) ID** - identifies your Microsoft 365 organization

> **Tip**: Keep this browser tab open - you'll copy these values into Leihs in Step 4.

![Application IDs](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-04-app-overview-ids.png)

## Step 2: Configure API Permissions

Now you need to grant the app permission to send emails.

### 2.1 Add the Mail.Send Permission

1. In the left sidebar, click **API permissions**
2. Click **Add a permission**

![Add Permission](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-05-api-permissions-add.png)

3. Select **Microsoft Graph** (the API for Microsoft 365 services)

![Select Microsoft Graph](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-06-select-graph-api.png)

4. Select **Delegated permissions** (this means the app acts on behalf of a signed-in user)
5. Search for `Mail.Send`
6. Check the box next to **Mail.Send** and click **Add permissions**

![Select Mail.Send](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-07-mail-send-permission.png)

### 2.2 Admin Consent (if required)

Some organizations require an administrator to approve permissions. If you see a warning about admin consent:

1. Click **Grant admin consent for [Your Organization]**
2. Confirm when prompted

> **Note**: The `Mail.Send` delegated permission typically doesn't require admin consent - users can consent individually when they authorize their mailbox.

For more details on permissions, see [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference).

## Step 3: Create a Client Secret

The client secret is like a password that Leihs uses to authenticate with Microsoft.

### 3.1 Generate the Secret

1. In the left sidebar, click **Certificates & secrets**

![Secrets Page](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-08-secrets-empty.png)

2. Click **New client secret**
3. Enter a description (e.g., "Leihs Email Integration")
4. Select an expiration period (maximum 24 months)

![Add Secret Dialog](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-09-add-secret-dialog.png)

### 3.2 Copy the Secret Value

5. Click **Add**
6. **Immediately** click the **copy button** next to the **Value** - this value is only shown once!

> **Warning**: Copy the **Value**, not the "Secret ID". The Value is the long string you need. If you navigate away without copying it, you'll need to create a new secret.

![Secret Created](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-10-secret-created.png)

> **Set a Calendar Reminder**: The secret expires after the period you selected (max 24 months). Set a reminder to renew it before it expires. See [Troubleshooting: Renewing an Expired Secret](#renewing-an-expired-client-secret) for the renewal process.

## Step 4: Configure Leihs

Now enter the Azure app details in Leihs.

### 4.1 Open Email Settings

1. Log in to Leihs as an administrator
2. Go to **Admin** → **Settings** → **Email**
3. The page shows two tabs: **Settings** (current configuration) and **Test & History** (send test emails, view sent log)

![Email Settings page](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-21-email-settings-top.png)

4. Click **Edit** to open the settings form

### 4.2 Enter the Microsoft 365 Configuration

In the **Microsoft 365 OAuth Settings** section:

- Check **Microsoft 365 OAuth Enabled**
- Set **MS365 Auth Mode** to **Delegated (OAuth per mailbox)** (this method) — see [Client Credentials with Exchange RBAC](#client-credentials-with-exchange-rbac) for the alternative
- **Client ID**: Paste the Application (client) ID from Step 1.4
- **Tenant ID**: Paste the Directory (tenant) ID from Step 1.4
- **Client Secret**: Paste the secret Value from Step 3.2
- Leave **Token URL** and **Graph Send URL** as their defaults — `{tenant_id}` / `{user_id}` placeholders are substituted automatically when emails are sent

Also configure:
- **default_from_address**: Enter the email address you'll send from (must match an authorized mailbox)
- **openssl_verify_mode**: Set to `none`

Click **Save**.

![Leihs Edit SMTP — Delegated mode](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-11-leihs-ms365-settings.png)

## Step 5: Connect a Mailbox

You need to authorize Leihs to send emails from a specific mailbox.

### 5.1 Add the Mailbox

1. In the Email Settings page, go to the **MS365 Mailboxes** tab
2. Click **Add Mailbox**
3. Enter the email address you want to send from
4. Click **Authorize with Microsoft**

![Add Mailbox](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-16-leihs-add-mailbox.png)

### 5.2 Sign In and Authorize

You'll be redirected to Microsoft's sign-in page:

1. Sign in with the Microsoft account that owns the mailbox
2. Review the permissions being requested:
   - "Send mail as you"
   - "Maintain access to data you have given it access to"
   - "View your basic profile"
3. Click **Accept**

![OAuth Consent Screen](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-17-oauth-consent.png)

### 5.3 Verify the Connection

After authorization, you'll be redirected back to Leihs. The mailbox should appear with status **Connected** and show a token expiration date.

![Mailbox Connected](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-18-mailbox-connected.png)

## Step 6: Test Email Sending

Verify everything works by sending a test email.

1. Go to the **Test & History** tab
2. Fill in the test email form:
   - **From Address**: Should show your connected mailbox
   - **To Address**: Enter your own email address
   - **Subject**: Enter a test subject
   - **Message**: Enter a test message
3. Click **Send Test Email**

![Send Test Email](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-19-send-test-email.png)

4. Check your inbox for the test email

![Email Received](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-20-email-received.png)

If the email arrives successfully, your Microsoft 365 email integration is complete!

### 6.1 Email History

Below the test form, the **Email History** table lists recent send attempts with status (Sent/Failed), retry count, and the response message returned by Microsoft Graph. Use it to verify both happy and error paths and to debug delivery problems.

![Email History](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-27-email-history.png)

---

## Troubleshooting

### Token Refresh

Access tokens expire after approximately 1 hour. Leihs automatically refreshes them using a refresh token - you don't need to do anything. You can see the current token expiration in the **MS365 Mailboxes** tab under **Token Expires**.

### Renewing an Expired Client Secret

Client secrets expire after the period you selected (maximum 24 months). When a secret expires, emails will fail with this error:

```
Failed to refresh MS365 token for sender: your-email@example.com
```

**To renew the secret:**

1. Create a new secret in Azure following [Step 3](#step-3-create-a-client-secret) (same process as the original)
2. In Leihs, go to **Admin** → **Settings** → **Email** → **Edit**
3. Replace the old Client Secret with the new one
4. Click **Save**
5. **Wait for the token to refresh**: The new secret will be used when Leihs next refreshes the access token. Check the **Token Expires** column in **MS365 Mailboxes** - after this time passes, the new secret will be active.
6. Once confirmed working, delete the old secret in Azure

> **Tip**: Create the new secret before the old one expires so you have time to update Leihs without email downtime.

### No Mailbox Configured Error

```
No MS365 mailbox configured for sender: other-pool@example.com
```

This means an inventory pool is trying to send from an email address that isn't set up as an MS365 mailbox in Leihs.

**Solutions:**
- Add and authorize that mailbox in the MS365 Mailboxes tab, OR
- Change the inventory pool's email address to match an existing authorized mailbox

### Permission Denied Errors

If you receive permission errors:
- Verify admin consent was granted (if required by your organization)
- Check that the mailbox user can sign in to Microsoft 365
- Confirm the correct API permissions are configured in Azure

### OAuth Callback Errors

If the authorization redirect fails:
- Verify the Redirect URI in Azure matches exactly: `https://YOUR-LEIHS-URL/admin/settings/smtp/ms365-callback`
- Ensure there's no trailing slash
- Confirm your Leihs instance is accessible via HTTPS

### Shared Mailbox Sign-In Issues

See [Appendix: Using a Shared Mailbox](#appendix-using-a-shared-mailbox-no-license-cost) for specific troubleshooting.

---

## Client Credentials with Exchange RBAC

This method uses the **Client Credentials** OAuth flow with **Exchange Online RBAC** (Role-Based Access Control) to control which mailboxes the app can send from. It is the recommended approach for enterprise environments because:

- **No interactive login** — the app authenticates with a client secret, no user sign-in required
- **Principle of Least Privilege** — an Exchange administrator explicitly scopes which mailbox(es) the app can access
- **No API permissions in Azure** — all permissions are managed via Exchange Online PowerShell, not in the Azure portal
- **Simpler Leihs setup** — just enter Client ID, Tenant ID, and Client Secret (no per-mailbox OAuth flow)

> **Important**: This method requires **Exchange Online administrator access** to run PowerShell commands. If you don't have Exchange admin access, use the [Delegated OAuth method](#prerequisites) above instead.

### RBAC Prerequisites

- **Microsoft 365 account** with access to [Microsoft Entra admin center](https://entra.microsoft.com)
- **Exchange Online administrator** access (to run PowerShell commands)
- **Leihs admin access** to configure email settings
- **A mailbox** to send from (regular or shared — no sign-in needed for this method)

### RBAC Step 1: Register an App in Azure

#### 1.1 Open the Microsoft Entra Admin Center

Go to [entra.microsoft.com](https://entra.microsoft.com) and sign in with your administrator account.

In the search bar, type **"App registrations"** and select it from the results.

![Search for App Registrations](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-01-search-app-reg.png)

#### 1.2 Create a New Registration

Click **New registration**.

![New Registration Button](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-02-app-reg-list.png)

#### 1.3 Configure the App

Fill in the registration form:

- **Name**: Enter a descriptive name like `Leihs Mail RBAC`
- **Supported account types**: Select **"Accounts in this organizational directory only"** (single tenant)
- **Redirect URI**: Leave blank — not needed for Client Credentials

Click **Register**.

![App Registration Form](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-03-register-form.png)

#### 1.4 Copy the Application IDs

After registration, copy these two values from the **Overview** page:

- **Application (client) ID**
- **Directory (tenant) ID**

![Application IDs](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-04-app-overview-ids.png)

> **Important — Do NOT add API permissions**: Unlike the Delegated method, you do **not** add `Mail.Send` (or any other permission) in the Azure portal. All permissions will be granted exclusively through Exchange RBAC in Step 4. Adding `Mail.Send` as an Application permission in Azure would grant **unscoped, organization-wide** access to all mailboxes — the opposite of what RBAC provides.

### RBAC Step 2: Create a Client Secret

#### 2.1 Generate the Secret

1. In the left sidebar, click **Certificates & secrets**

![Secrets Page](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-05-secrets-empty.png)

2. Click **New client secret**
3. Enter a description (e.g., "Leihs RBAC")
4. Select an expiration period (maximum 24 months)

![Add Secret Dialog](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-06-add-secret-dialog.png)

#### 2.2 Copy the Secret Value

5. Click **Add**
6. **Immediately** copy the **Value** — it is only shown once!

> **Warning**: Copy the **Value**, not the "Secret ID". If you navigate away without copying, you'll need to create a new secret.

![Secret Created](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-07-secret-created.png)

> **Set a Calendar Reminder**: The secret expires after the period you selected. Set a reminder to renew it before expiration.

### RBAC Step 3: Get the Service Principal Object ID

The Exchange RBAC commands need the **Service Principal Object ID**, which is different from the App Registration Object ID you see on the Overview page.

#### 3.1 Find the Enterprise Application

In the Entra admin center search bar, type **"Enterprise applications"** and select it.

![Search Enterprise Applications](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-08-search-enterprise-apps.png)

#### 3.2 Search for Your App

1. Click **All applications** in the left sidebar
2. Search for your app name (e.g., "Leihs RBAC")

![Enterprise Applications List](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-09-enterprise-apps-list.png)

#### 3.3 Copy the Object ID

Click on your application and copy the **Object ID** from the Overview page.

![Service Principal Object ID](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-10-sp-object-id.png)

> **Note**: This Object ID (from **Enterprise applications**) is the Service Principal Object ID. It is different from the Object ID shown in **App registrations**. The Exchange PowerShell commands require the Service Principal Object ID.

You should now have three values saved:
1. **Application (client) ID** — from Step 1.4
2. **Directory (tenant) ID** — from Step 1.4
3. **Service Principal Object ID** — from this step

### RBAC Step 4: Set Up Exchange RBAC

This step uses **Exchange Online PowerShell** to register the app in Exchange and restrict it to specific mailboxes.

#### 4.1 Open Azure Cloud Shell

Go to [portal.azure.com](https://portal.azure.com) and click the **Cloud Shell** icon (terminal icon) in the top toolbar. Select **PowerShell** if prompted.

![Open Cloud Shell](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-11-cloudshell-install.png)

#### 4.2 Install and Connect to Exchange Online

```powershell
# Install the Exchange Online module (only needed once)
Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser -Force

# Connect to Exchange Online
Connect-ExchangeOnline
```

![Connect to Exchange Online](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-12-cloudshell-connect.png)

#### 4.3 Register the Service Principal in Exchange

```powershell
New-ServicePrincipal -AppId "YOUR_CLIENT_ID" -ObjectId "YOUR_SP_OBJECT_ID" -DisplayName "Leihs Mail RBAC"
```

Replace `YOUR_CLIENT_ID` with the Application (client) ID and `YOUR_SP_OBJECT_ID` with the Service Principal Object ID.

![New Service Principal](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-13-ps-new-sp-result.png)

#### 4.4 Create a Management Scope

This restricts the app to send only from specific mailboxes. Replace the email address with your Leihs sending mailbox:

```powershell
New-ManagementScope -Name "Leihs Mailbox" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'your-leihs-mailbox@example.com'"
```

![Management Scope Created](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-14-ps-mgmt-scope-result.png)

> **Tip**: To allow multiple mailboxes, use an `-or` filter:
> ```powershell
> New-ManagementScope -Name "Leihs Mailboxes" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'mailbox1@example.com' -or PrimarySmtpAddress -eq 'mailbox2@example.com'"
> ```

#### 4.5 Assign the Mail.Send Role

```powershell
New-ManagementRoleAssignment -App "YOUR_CLIENT_ID" -Role "Application Mail.Send" -CustomResourceScope "Leihs Mailbox"
```

Use the same scope name from Step 4.4 for `-CustomResourceScope`.

![Role Assignment](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-15-ps-role-assignment-result.png)

### RBAC Step 5: Verify the RBAC Configuration

Verify that the permissions are set correctly:

```powershell
# Should show InScope: True for the allowed mailbox
Test-ServicePrincipalAuthorization -Identity "YOUR_SP_OBJECT_ID" -Resource "your-leihs-mailbox@example.com"

# Should show InScope: False for any other mailbox
Test-ServicePrincipalAuthorization -Identity "YOUR_SP_OBJECT_ID" -Resource "other-user@example.com"
```

![RBAC Verification](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-rbac-16-ps-test-verification.png)

> **Note**: RBAC changes can take **up to 30 minutes** to propagate. If the verification doesn't show the expected results, wait and try again.

### RBAC Step 6: Configure Leihs

> **Status**: Client Credentials (RBAC) support is implemented in Leihs ([PR #2030](https://github.com/leihs/leihs/pull/2030)) and verified end-to-end against the Microsoft Graph API.

1. Log in to Leihs as an administrator
2. Go to **Admin** → **Settings** → **Email** → **Edit**

In the **Microsoft 365 OAuth Settings** section of the Edit modal:

3. Check **Microsoft 365 OAuth Enabled**
4. Set **MS365 Auth Mode** to **Client Credentials (RBAC)**
5. Fill in:
   - **Client ID**: the Application (client) ID from RBAC Step 1.4
   - **Tenant ID**: the Directory (tenant) ID from RBAC Step 1.4
   - **Client Secret**: the secret Value from RBAC Step 2.2
   - Leave **Token URL** and **Graph Send URL** as their defaults — `{tenant_id}` / `{user_id}` placeholders are substituted automatically
   - Set **default_from_address** to the mailbox you configured in the Management Scope (RBAC Step 4.4)
6. Click **Save**

![Edit SMTP — Client Credentials (RBAC) selected](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-24-edit-modal-rbac.png)

> No per-mailbox setup is needed in the "MS365 Mailboxes" tab — in Client Credentials mode that tab is not shown. Authentication uses the client secret directly and the Exchange Management Scope controls which mailboxes the app can send from.

After saving, the read-only **Settings** tab shows the active RBAC configuration:

![Settings tab — RBAC mode active](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-22-settings-rbac.png)

### RBAC Step 7: Test Email Sending

1. Open the **Test & History** tab in Email Settings
2. Fill in the test email form:
   - **From Address**: an address inside the Management Scope you configured
   - **To Address**: your test recipient
   - **Subject** and **Message**
3. Click **Send Test Email**

![Send Test Email](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-19-send-test-email.png)

The email should arrive showing the sender as the mailbox you configured in the RBAC scope:

![Email Received](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-20-email-received.png)

The **Email History** table below the test form records each attempt with status, retry count and the message returned by Microsoft Graph — useful for verifying both happy and error paths (e.g. an `ErrorInvalidUser` 404 for a sender outside the Management Scope).

![Email History](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-27-email-history.png)

### RBAC Troubleshooting

#### ErrorAccessDenied (HTTP 403)

```
Access is denied. Check credentials and try again.
```

This means the app tried to send from a mailbox that is **not in the RBAC scope**. Check:
- The `from_address` in Leihs matches the mailbox in your Management Scope
- The Management Scope filter is correct (check spelling of the email address)
- RBAC has finished propagating (wait up to 30 minutes after changes)

#### Token Acquisition Failure

If Leihs cannot obtain a token:
- Verify the **Client ID**, **Tenant ID**, and **Client Secret** are correct
- Check that the client secret has not expired
- Ensure the app registration still exists in Azure

#### Secret Expiry

Client secrets expire after the period you selected (max 24 months). When a secret expires, emails will stop sending.

**To renew**: Create a new secret in Azure (same process as [RBAC Step 2](#rbac-step-2-create-a-client-secret)), update it in Leihs settings, then delete the old secret in Azure.

#### RBAC Propagation Delay

Changes to Exchange RBAC (new scopes, role assignments, or modifications) can take **up to 30 minutes** to take effect. If you just set up or changed RBAC and are getting errors, wait and retry.

---

## References

- [Microsoft Entra: Register an application](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) - Official guide for app registration
- [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference) - Details on Mail.Send and other permissions
- [Microsoft Graph sendMail API](https://learn.microsoft.com/en-us/graph/api/user-sendmail) - Technical API documentation
- [Azure Portal](https://portal.azure.com) - Where you manage app registrations
- [Microsoft 365 Admin Center](https://admin.microsoft.com) - Where you manage users and mailboxes
- [Limit application permissions to specific Exchange Online mailboxes](https://learn.microsoft.com/en-us/graph/auth-limit-mailbox-access) - Microsoft's guide to Exchange RBAC for Graph API
- [Exchange Online PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/exchange-online-powershell) - PowerShell module for Exchange RBAC setup

---

## Appendix: Using a Shared Mailbox (No License Cost)

> **Note**: This appendix applies only to the **[Delegated OAuth](#prerequisites)** method. With [Client Credentials (RBAC)](#client-credentials-with-exchange-rbac), shared mailboxes work without any special setup — the app authenticates with a client secret, so the mailbox does not need to be able to sign in.

A shared mailbox doesn't require a Microsoft 365 license, making it a cost-effective option for sending system notifications. However, shared mailboxes normally can't sign in — and the Delegated OAuth method requires a sign-in to authorize the mailbox. You need to enable sign-in first.

> **Note**: Microsoft's documentation is ambiguous about whether sign-in on shared mailboxes is officially supported long-term. This approach works, but for enterprise environments you may want to use a licensed service account or the [Client Credentials (RBAC)](#client-credentials-with-exchange-rbac) method instead.

### A.1 Create the Shared Mailbox

1. Go to [Exchange Admin Center](https://admin.exchange.microsoft.com)
2. Navigate to **Recipients** → **Mailboxes** → **Add a shared mailbox**
3. Enter a name and email address for your notifications mailbox

![Create Shared Mailbox](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-12-create-shared-mailbox.png)

### A.2 Enable Sign-In for the Shared Mailbox

1. Go to [Microsoft 365 Admin Center](https://admin.microsoft.com)
2. Navigate to **Users** → **Active Users** (not "Shared mailboxes"!)
3. Find your shared mailbox in the user list

![Active Users List](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-13-admin-users-list.png)

4. Click on the mailbox and then **Reset password** to set a password

![Reset Password](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-14-reset-password.png)

5. In the user settings, you'll see **Sign-in blocked** - click **Unblock sign-in**

![Sign-in Blocked](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-15-signin-blocked.png)

6. **Wait 15-30 minutes** for the changes to propagate through Microsoft's systems

### A.3 Authorize in Leihs

Once sign-in is enabled, you can authorize the shared mailbox in Leihs just like a regular mailbox (see [Step 5](#step-5-connect-a-mailbox)).
