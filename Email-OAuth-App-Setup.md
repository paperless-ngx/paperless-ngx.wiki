> ⚠️ _Note: these instructions are user-maintained_

In both cases you will need to specify your Paperless-ngx installation's Redirect URI as e.g. 'https://paperless.example.com/api/oauth/callback/'

### Gmail

1. Login to the Google Cloud Console and create a Project.

2. In the Cloud Console, navigate to the **“APIs & Services”** > **“Library”** section and enable **Gmail API**

3. In the Cloud Console, navigate to the **“APIs & Services”** > **“OAuth Consent Screen”** section and create a screen. Make no changes to the "Scopes" page.

4. Under **"Credentials"** create a new **"OAuth client ID"**, choose a web application and set the **authorized javascript origins** and **redirect URI**

5. Obtain Client ID and Client Secret. Simply copy it in your created "OAuth 2.0 Client IDs" in "Credentials" (Or download the `.json` files)

6. If you run paperless on docker,`PAPERLESS_OAUTH_CALLBACK_BASE_URL=<redirect URI>`, `PAPERLESS_<Email Platform>_OAUTH_CLIENT_ID=<Client ID>` and `PAPERLESS_<Email Platform>_OAUTH_CLIENT_ID=<Client Secret>` in docker.env. Remember to save and restart the container(s). 

    a. If you are using google personal, you need to add the the user account (the gmail account you want to use) into **"Test users"** in **"OAuth consent screen"**

7. If you doing this correctly, after restart you will see a `Connect <Email Platform> Account` button, click and follow the instruction of the corresponding platform. 

8. After finish, add the account in Pperless-ngx WebGUI, it should automcatilly open a panel allow you to input the username, all other credentials should already been done. Simply save the email account. Check the IMAP Server, IMAP Port should be `imap.gmail.com` and `993` (Subject to change base on Google ICMP policy)

9. Congrats :)


### Outlook

See https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app and https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-configure-app-access-web-apis

1. Login to the Azure portal, open the App registrations page, and click New registration.

2. Choose the account type (single tenant vs multi-tenant).
   For personal M365 accounts use the option `Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)`.

3. Set redirect URI.

4. Navigate to the Authentication tab. Set "Implicit grant and hybrid flows" to allow both access and id tokens,

5. Navigate to the Certificates & Secrets tab and add a new secret and note this **value** (not ID).

8. Finally, on the "Overview" tab obtain the "Application (client) ID"