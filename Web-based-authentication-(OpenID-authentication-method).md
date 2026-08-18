Since version 0.44b, the Keycloak PSSO extension supports the [Web based authentication](https://developer.apple.com/documentation/authenticationservices/implementing-web-based-authentication).

The web based authentication, which is introduced by macOS 27, allows logging into a macOS device via a web browser, allowing the enterprise to customize the authentication flow (such as by requiring MFA) when the user logs into a macOS.

To configure Keycloak to use OpenID, you need to do the following:

- create a confidential client, you can call it "psso-oidc", for example.
- on the Advanced settings for this client, turn on "Pushed authorization request required": 

<img width="730" height="82" alt="Screenshot 2026-07-15 at 14 13 06" src="https://github.com/user-attachments/assets/c4beaaac-85de-4251-b6e9-1326d6c11f8d" />

- create the following client scopes and add them to your client as optional (don't add them as default): 

```
urn:apple:platformsso
urn:apple:platformsso:auth:auth-prompt
urn:apple:platformsso:auth:login
urn:apple:platformsso:auth:elevation
urn:apple:platformsso:auth:unlock
urn:apple:platformsso:auth:temporary-session
urn:apple:platformsso:auth:setup-assistant
urn:apple:platformsso:auth:password-change
urn:apple:platformsso:auth:fallback
urn:apple:platformsso:auth:refresh
urn:apple:platformsso:auth:create-user
```

A comprehensive list of these scopes and when they are used can be found here: https://developer.apple.com/documentation/authenticationservices/implementing-web-based-authentication#Interpret-Platform-SSO-authorization-scopes

> Note: You only need to add these scopes if your SSO extension is configured to use them by setting the `includePlatformSSOAuthorizationScopes` to true. Our companion Weblogin SSO Extension made this option configurable.

- On the "Platform Single Sign-on" tab under "Realm settings", add the client ID (name) and the credentials for this client: 


<img width="1077" height="450" alt="Screenshot 2026-07-15 at 14 21 42" src="https://github.com/user-attachments/assets/c4869425-a1ff-41db-b6eb-9f900bbbb47c" />

### Considerations about the OpenID authentication method

The way the OpenID authentication method is supported by this extension is basically that the scope (see above) is ignored when SSO tokens are obtained, which means that as long as the scope starts with `urn:apple:platformsso:auth`, it will issue a token.

But the admin can create authentication flows which requires different authentication methods based on the type of token. It can be done by using the "Conditional - client scope" conditional.

A good way to think of this is, for example, if you want the user to always use OTP when logging in the macOS or when registering for PSSO, but not when unlocking the screen. The flow would be something like this: 

<img width="1144" height="584" alt="Screenshot 2026-07-15 at 14 28 47" src="https://github.com/user-attachments/assets/2e6eeaed-b768-4187-94fc-ccd8ada9a9f8" />

The "Client scope" conditional would be configured like this: 

<img width="578" height="626" alt="Screenshot 2026-07-15 at 14 29 41" src="https://github.com/user-attachments/assets/27481b18-4f5e-4835-95c5-13fea4d92424" />

## Password synchronization

Apple documents how password synchronization can be implemented here: https://developer.apple.com/documentation/authenticationservices/implementing-web-based-authentication#Sync-the-password

For keycloak, an easy way is to add this to your custom login theme on the following files:

- On `theme.properties`

Add 

`platform-sso.js` to your scripts configuration. For example: 

`scripts=js/platform-sso.js` 

- Under `resources`

Add this file to an existing (or just created) `js` folder under `resources`: 

```
/*
 * Apple Platform SSO password sync.
 *
 * Loaded via the `scripts=` entry in theme.properties, so it is injected into
 * every login page without modifying login.ftl. Theme scripts run from the
 * <head> (before the form exists), so we wait for DOMContentLoaded and attach
 * to Keycloak's login form (id "kc-form-login").
 */
(function () {
  "use strict";

  function syncPasswordWithPlatformSSO() {
    // Platform SSO is only present in Apple's managed WebViews; on any other
    // client this is a no-op, since password sync is a supplementary feature.
    if (!(window.apple && window.apple.platformSSO)) {
      return;
    }

    var passwordField = document.getElementById("password");
    if (!passwordField) {
      return;
    }

    if (typeof window.apple.platformSSO.syncPassword === "function") {
      window.apple.platformSSO.syncPassword(passwordField.value);
    }
  }

  function attach() {
    // Keycloak's login form id is "kc-form-login"; fall back to whichever form
    // actually contains the password field, to stay robust across versions.
    var form = document.getElementById("kc-form-login");
    if (!form) {
      var pw = document.getElementById("password");
      form = pw ? pw.closest("form") : null;
    }
    if (!form) {
      return;
    }

    form.addEventListener("submit", function () {
      syncPasswordWithPlatformSSO();
      // Form submission continues normally.
    });
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", attach);
  } else {
    attach();
  }
})();

```

When this is done and `AllowWebLoginPasswordSync` is set to `true` on your Extensible SSO profile, macOs will capture the user password used on Keycloak and synchronize it to the local account.

