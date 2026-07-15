Since version 0.44b, the Keycloak PSSO extension supports the [Web based authentication](https://developer.apple.com/documentation/authenticationservices/implementing-web-based-authentication).

The web based authentication, which is introduced by macOS 27, allows logging into a macOS device via a web browser, allowing the enterprise to customize the authentication flow (such as by requiring MFA) when the user logs into a macOS.

To configure Keycloak to use OpenID, you need to do the following:

- create a confidential client, you can call it "psso-oidc", for example.
- on the Advanced settings for this client, turn on "Pushed authorization request required": 

<img width="730" height="82" alt="Screenshot 2026-07-15 at 14 13 06" src="https://github.com/user-attachments/assets/c4beaaac-85de-4251-b6e9-1326d6c11f8d" />

- create the following client scopes and add them to your client as optional (don't add them as default): 

```
urn:apple:platformsso
urn:apple:platformsso:auth::auth-prompt
urn:apple:platformsso:auth::login
urn:apple:platformsso:auth::elevation
urn:apple:platformsso:auth::unlock
urn:apple:platformsso:auth::temporary-session
urn:apple:platformsso:auth::setup-assistant
urn:apple:platformsso:auth::password-change
urn:apple:platformsso:auth::fallback
urn:apple:platformsso:auth::refresh
urn:apple:platformsso:auth::create-user
```

A comprehensive list of these scopes and when they are used can be found here: https://developer.apple.com/documentation/authenticationservices/implementing-web-based-authentication#Interpret-Platform-SSO-authorization-scopes

- On the "Platform Single Sign-on" tab under "Realm settings", add the client ID (name) and the credentials for this client: 


<img width="1077" height="450" alt="Screenshot 2026-07-15 at 14 21 42" src="https://github.com/user-attachments/assets/c4869425-a1ff-41db-b6eb-9f900bbbb47c" />

### Considerations about the OpenID authentication method

The way the OpenID authentication method is supported by this extension is basically that the scope (see above) is ignored when SSO tokens are obtained, which means that as long as the scope starts with `urn:apple:platformsso:auth`, it will issue a token.

But the admin can create authentication flows which requires different authentication methods based on the type of token. It can be done by using the "Conditional - client scope" conditional.

A good way to think of this is, for example, if you want the user to always use OTP when logging in the macOS or when registering for PSSO, but not when unlocking the screen. The flow would be something like this: 

<img width="1144" height="584" alt="Screenshot 2026-07-15 at 14 28 47" src="https://github.com/user-attachments/assets/2e6eeaed-b768-4187-94fc-ccd8ada9a9f8" />

The "Client scope" conditional would be configured like this: 

<img width="578" height="626" alt="Screenshot 2026-07-15 at 14 29 41" src="https://github.com/user-attachments/assets/27481b18-4f5e-4835-95c5-13fea4d92424" />
