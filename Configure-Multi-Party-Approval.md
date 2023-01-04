
This article describes how you can configure the Just-in-Time Access application to support multi-party approval.

Multi-party approval requires additional configuration and is disabled by default.


## Grant the Just-in-Time Access application permission to sign tokens

Grant the **Service Account Token Creator** role (`roles/iam.serviceAccountTokenCreator`)
to the application's service account. This role lets the Just-In-Time Access application use 
the service account to sign and verify activation tokens.
 
```
APPENGINE_VERSION=$(gcloud app versions list --service default --hide-no-traffic --format "value(version.id)")
SERVICE_ACCOUNT=$(gcloud app versions describe $APPENGINE_VERSION --service default --format "value(serviceAccount)")

gcloud iam service-accounts add-iam-policy-binding $SERVICE_ACCOUNT \
    --member "serviceAccount:$SERVICE_ACCOUNT" \
    --role "roles/iam.serviceAccountTokenCreator"
```

## Configure SMTP

The Just-In-Time Access application notifies users about multi-party approval requests by email. 
To send email, the application needs access to an SMTP mail server. You can use your corporate 
email server for this purpose, or you can use a provider such as SendGrid or MailGun for this purpose.

<details>
<summary><b>Google Workspace</b></summary>

You can let the Just-In-Time Access application send email through Google Workspace by using 
[the Gmail SMTP server](https://support.google.com/a/answer/176600?hl=en#gmail-smpt-option) and a 
dedicated Google Workspace user account.

To create a new user account in Google Workspace, do the following:


1.  Open the [Google Workspace Admin Console](https://admin.google.com/) and sign in as a super-admin user.
2.  In the menu, go to **Directory > Users** and click **Add new user** to create a user.
3.  Provide an appropriate name and email address such as the following:
    1. **First Name**: a name such as `JIT Access`
    2. **Last Name**: a name such as `Notifications`
    3. **Primary email**: an email address such as `jitaccess-notifications`

4.  Click **Manage user's password, organizational unit, and profile photo** and configure the following settings:
    4. **Password**: Select **Create password** and set a password.
    5. **Ask for a password change at the next sign-in**: **Disabled**.
5.  Click **Add new user**.
1.  Click **Done**.

Now create an [app password](https://support.google.com/accounts/answer/185833?hl=en) for the new user account:

1.  Open an incognito browser window and go to [Google Accounts](https://accounts.google.com/).
2.  Sign in with the new user account that you created.
3.  Go to **Security > Signing in to Google > 2-step verification** and follow the steps to [turn on 2-step verification](https://support.google.com/accounts/answer/185839).
4.  Go to **Security > Signing in to Google > App passwords**

    :pencil2: **Note**: The **App passwords** link isn't shown if you haven't turned on 2-step verification yet.
    
5.  On the **App passwords** page, use the following settings:
    1. **Select app**: Select **Mail **
    2. **Select device**: **Select **Other** and enter a name such as `JIT Access`
6.  Click **Generate**.

    Take note of the generated app password, because you need it later.

</details>

Update the configuration of the Just-in-Time Access application:

1.  Download the configuration file that you used previously to deploy the application and save it to a file app.yaml:

    ```
    APPENGINE_VERSION=$(gcloud app versions list --service default --hide-no-traffic --format "value(version.id)")
    APPENGINE_APPYAML_URL=$(gcloud app versions describe $APPENGINE_VERSION --service default --format "value(deployment.files.'app.yaml'.sourceUrl)")
    
    curl -H "Authorization: Bearer $(gcloud auth print-access-token)" $APPENGINE_APPYAML_URL -o app.yaml
    ```

1.  Open the file `app.yaml` in an editor and add the following configuration options:

    <details>
    <summary><b>Google Workspace</b></summary>

    ```
        SMTP_SENDER_ADDRESS: email_address
        SMTP_USERNAME: email_address
        SMTP_PASSWORD: app_password
    ```

    Replace the following:

    *   `email_address`: the email address of the Google Workspace user that you created previously, for example `jitaccess-notifications@example.org`
    *   `app_password`: the app password that you created previously

    </details>

    <details>
    <summary><b>Other email provider</b></summary>

    ```
        SMTP_HOST: SERVER
        SMTP_SENDER_ADDRESS: email_address
        SMTP_USERNAME: email_address
        SMTP_PASSWORD: PASSWORD
    ```

    Replace the following:

    *   `server`: the server name to use for SMTP
    *   `email_address`: the email address of the Google Workspace user that you created previously, 
        for example `[jitaccess-notifications@example.org](mailto:jitaccess-notifications@example.org)`
    *   `password`: the password for SMTP authentication

    For additional configuration options, see [Configuration](https://github.com/GoogleCloudPlatform/jit-access/wiki/Configuration).
    
    </details>

    :pencil2: **Note**: Make sure that the lines use the same indentation as existing items in the `env_variables` section.

1. Deploy the application with the updated configuration:

    ```
    gcloud app deploy --appyaml app.yaml
    ```
