## What is a registration token?

On Platform Single Sign-on, you can use a Registration Token to perform a silent Device registration. This is useful especially for shared machines, where Device Registration occurs automatically. But it is also recommended to add extra security so that it provides a way to identify that a given machine is enrolled on a certain MDM.

Apple gives very little recommendations regarding Registration Tokens. See [this documentation](https://support.apple.com/guide/deployment/platform-sso-for-macos-dep7bbb05313/web) on the item "Set up Platform Single Sign-on). Here, a Registration Token is used as an _alternative_ to device attestation.

However, we chose to do things in a different way with this extension:

- Attestation is _always_ required, so we know it is a legit Apple device being registered
- Registration Token can be used _in addition to_ attestation.

We recommend always using a Registration Token.

So, if this extension is configured to require a Registration Token, device registration will occur without any user login. But if Registration Token isn't required, the user will be prompted to login to the Keycloak-based IdP.

## How to configure Registration Token?

To configure Registration Token, you need to:

- add a `RegistrationToken` key and value to your SSO Extension configuration profile
- Enable it on Keycloak

On your SSO Extension profile, add the following:

```
<key>RegistrationToken</key>
<string>yoursecrettoken</string>
```

On Keycloak, go to Realm Settings, find the "Platform Single Sign-on" tab, and:

- enable "Require Registration Token" and
- fill out the Registration Token with the same token you have on your profile

<img width="930" height="288" alt="Screenshot 2026-02-27 at 09 14 38" src="https://github.com/user-attachments/assets/defb3f4f-b162-4601-92a1-53318f607dc8" />

**Note:** If Registration Token isn't required on Keycloak but one is sent anyway, the registration will fail. Either require Registration Token when your MDM has it configured, or disable the requirement.


## Considerations to the Simplified Setup/403 flow

When the MDM serves a PSSO profile via a https address, as described at https://developer.apple.com/documentation/devicemanagement/implementing-platform-sso-during-automated-device-enrollment, the Registration Token is no longer treated as a confidential token.

In that case, we suggest that you take the following measures:

- use a dummy registration token value for those exposed profiles
- register a dummy registration token on your PSSO configurations on Keycloak
- configure an external service that can be used to check with your MDM if a given device is "yours", ie., registered from ABM/ASM and assigned to your MDM:

<img width="1127" height="586" alt="Screenshot 2026-11-04 at 14 54 59" src="https://github.com/user-attachments/assets/b2e45a64-972f-43db-904a-56d10fb6b2b0" />


This way, you can be sure that only your devices can be registered into Keycloak.

Use a secret Registration Token for those profiles that are installed via MDM - this way, you can have the profiles used for Setup Assistant having a not-so-secret Registration Token, making sure the device itself will be checked, and a more confidential Registration Token to be used on profiles for after-setup registration.


