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

![Application IDs](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-04-app-overview-ids.png)

> **Tip**: Keep this browser tab open - you'll copy these values into Leihs in Step 4.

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
3. Click **Edit** to open the settings form

### 4.2 Enter the Microsoft 365 Configuration

In the **Microsoft 365 OAuth Settings** section:

- Check **Microsoft 365 OAuth Enabled**
- **Client ID**: Paste the Application (client) ID from Step 1.4
- **Tenant ID**: Paste the Directory (tenant) ID from Step 1.4
- **Client Secret**: Paste the secret Value from Step 3.2
- Leave **Token URL** and **Graph Send URL** as their defaults

Also configure:
- **default_from_address**: Enter the email address you'll send from (must match an authorized mailbox)
- **openssl_verify_mode**: Set to `none`

Click **Save**.

![Leihs MS365 Settings](https://raw.githubusercontent.com/wiki/eins78/leihs/images/email-ms365-11-leihs-ms365-settings.png)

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

## References

- [Microsoft Entra: Register an application](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) - Official guide for app registration
- [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference) - Details on Mail.Send and other permissions
- [Microsoft Graph sendMail API](https://learn.microsoft.com/en-us/graph/api/user-sendmail) - Technical API documentation
- [Azure Portal](https://portal.azure.com) - Where you manage app registrations
- [Microsoft 365 Admin Center](https://admin.microsoft.com) - Where you manage users and mailboxes

---

## Appendix: Using a Shared Mailbox (No License Cost)

A shared mailbox doesn't require a Microsoft 365 license, making it a cost-effective option for sending system notifications. However, shared mailboxes normally can't sign in - you need to enable sign-in first.

> **Note**: Microsoft's documentation is ambiguous about whether sign-in on shared mailboxes is officially supported long-term. This approach works, but for enterprise environments you may want to use a licensed service account instead.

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
