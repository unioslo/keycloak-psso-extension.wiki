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
- we also recommend adding the `offline_access` scope, if it is not assigned already to this client. But add it is as `optional`.

**Note:** If you use the `offline_access` scope, set the `Access token lifespan` under your client configuration to a higher value. This will determine how long an SSO session will last without re-authentication: 

<img width="572" height="235" alt="Screenshot 2025-12-04 at 09 53 57" src="https://github.com/user-attachments/assets/5a1cd9fb-79f2-4758-b628-d55da1f60e72" />

You find that configuration under Client > Your Client > Advanced.


## Enable the Required action

On your Authentication menu, enable the Required Action so that users can see their authentication credentials on their Account menu:

<img width="1484" height="200" alt="Screenshot 2025-11-30 at 12 00 59" src="https://github.com/user-attachments/assets/5a0b3e33-55ee-4374-9928-f6033daec496" />

## Add the Authenticator to your flow

You need to add the authenticator on your authentication flow so that Keycloak recognizes the authentication token send from the SSO Extension. You add it on your flow right under the Cookies authenticator: 

<img width="1198" height="439" alt="Screenshot 2025-11-30 at 12 03 25" src="https://github.com/user-attachments/assets/4e020177-70c3-4177-8608-26df9fb28ea4" />

## Add the `/.well-known/apple-app-site-association` endpoint to the domain of your IDP:

This needs to be available from the endpoint above:

```
{
  "authsrv": {
    "apps": [
      "<YOURTEAM>.no.uio.WebloginSSO"
    ]
  },
  "webcredentials": {
    "apps": [
      "<YOURTEAM>.no.uio.WebloginSSO"
    ]
  }
}
```

You might want to change `no.uio.WebloginSSO` to whatever the bundle identifier of your SSO Extension. This will allow the SSO Extension to send requests to your Keycloak instance. 

# Features and topics

- [Design and interaction between this extension and a PSSO Extension](Design-and-interaction-between-this-extension-and-a-PSSO-Extension)
- [Web-based authentication (OpenID authentication method)](Web-based-authentication-(OpenID-authentication-method))
- [Smartcard and Tap-to-Login registration](Smartcard-and-Tap-to-Login-registration)
- [QR badge sign-in](QR-badge-sign-in)
- [Simple Authentication for Setup Assistant](Simple-Authentication-for-Setup-Assistant)
- [Using a Registration Token](Using-a-Registration-Token)
- [Delivering a Kerberos TGT with the Platform SSO login response](Kerberos-TGT-delivery)
- [API](API)
