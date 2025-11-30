Welcome to the keycloak-psso-extension wiki!


# Configuration

After installing the extension on your keycloak instance, you need to do a few things. 
This configuration is based on the assumption that [companion SSO Extension](https://github.com/unioslo/weblogin-mac-sso-extension) is being used. If you have built your own extension, things might vary here.

## Create a client scope

A client scope called `urn:apple:platformsso` needs to be created. It will be added to the client. It can be empty, that is, it doesn't need any mapper or claim on it.

## Create a client

Create a non-confidential OIDC client with these characteristics:

- the valid redirect uri must be `weblogin-sso://idp-login-redirect`
- add the client scope you created, called `urn:apple:platformsso`.
- if the `offline_access` client scope is added to this client, we recommend it to be removed. 

## Enable the Required action

On your Authentication menu, enable the Required Action so that users can see their authentication credentials on their Account menu:

<img width="1484" height="200" alt="Screenshot 2025-11-30 at 12 00 59" src="https://github.com/user-attachments/assets/5a0b3e33-55ee-4374-9928-f6033daec496" />

## Add the Authenticator to your flow

You need to add the authenticator on your authentication flow so that Keycloak recognizes the authentication token send from the SSO Extension. You add it on your flow right under the Cookies authenticator: 

<img width="1198" height="439" alt="Screenshot 2025-11-30 at 12 03 25" src="https://github.com/user-attachments/assets/4e020177-70c3-4177-8608-26df9fb28ea4" />




