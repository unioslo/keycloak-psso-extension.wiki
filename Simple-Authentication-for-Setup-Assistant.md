When users enroll to Platform SSO when setting up a new Mac, usually there's a device registration where the user authenticates with the IDP password: 

<img width="1009" height="665" alt="psso2" src="https://github.com/user-attachments/assets/4b6e9e2c-cb6e-4aa9-90ea-bdb13d6e80dd" />

That authentication gives the macOS SSO extension some tokens. This is interesting for one reason:

When it comes to the user registration, the user needs to authenticate with the IdP with its native interface. For example: 

<img width="980" height="698" alt="userreg3" src="https://github.com/user-attachments/assets/5a67cd61-8dbd-489a-8ba2-4db08cb9065f" />

The main purpose here is to use 2FA. So it is a bit of a hassle that the user must type the username and password again.

To avoid this, we developed another authenticator just for the purpose of Setup Assistant: 

<img width="807" height="191" alt="Screenshot 2026-05-15 at 14 43 42" src="https://github.com/user-attachments/assets/869e5385-589d-49e4-884b-86d598a589ef" />

This will take a refresh token which was received by the SSO extension and sends it to Keycloak as a header. If valid, Keycloak will skip username and password and either return back with a fully authenticated user, or will display 2FA if you configured the flow for that.

In order to use this authenticator during Setup Assistant, configure a flow for the PSSO client, for example, like this: 

<img width="904" height="724" alt="Screenshot 2026-05-15 at 14 46 52" src="https://github.com/user-attachments/assets/5654d8c9-3392-4789-a85e-dff9c589de7e" />

We recommend that you use a dedicated flow for the PSSO client so that only in that situation it will use this authenticator. 
