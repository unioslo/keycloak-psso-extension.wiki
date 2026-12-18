Starting on version 0.59b, this extension supports sending groups on the ID token. This can be used so that admins can assign different groups for users on Macs, giving them admin rights or fine-grained rights.

You can read more about group memberships on https://developer.apple.com/documentation/devicemanagement/extensiblesinglesignon/platformsso-data.dictionary

On your PlatformSSO data on your profile, you can configure these two keys: 

``` 
UserAuthorizationMode
NewUserAuthorizationMode
``` 

For example: 

``` 
                                <key>UserAuthorizationMode</key>
                                <string>Groups</string>
``` 

When using this option, whenever adding any of the keys below, the SSO extension will send a request to Keycloak when obtaining an SSO token to include these groups in the ID token _if_ the user is a member of them:

``` 
AdministrationGroups
AdditionalGroups
AuthorizationGroups
``` 

You can find more information here: https://github.com/unioslo/weblogin-mac-sso-extension/wiki/Group-configuration

On Keycloak, you can configure a few options regarding this: 

<img width="1088" height="210" alt="Screenshot 2026-12-18 at 12 35 26" src="https://github.com/user-attachments/assets/0f416004-59cc-4167-bfc3-e9753c0269b8" />

Here, `Groups claim` is where the group information will be retrieved. Usually, it's the name of the attribute containing group membership. If you add the build in "Groups" client scope, this will be "groups".

`Group request claim name` is the claim name the SSO extension will use to send the list of the groups to be checked. The default is `groups`.
`Group response claim name` is the attribute name Keycloak will add the groups fetched from `Groups claim` when adding the membership information on the ID token. The default is `groups`.

If you don't touch these configurations, if the MDM is configured to request group membership, it will do so by asking for `groups`. If you have a `groups` configured on your peso client, it will get them there. If not, no information will be sent.

When configuring the `groups` client scope, be careful when mapping groups. Avoid turning off the option to send the `full path`. If you turn it off, there is a risk that a nested group will be sent with the permissions, and you might not want that. For example:

The SSO extension asks if user a is member of the `mac-admin` group.
The user is member of `/somegroup/mac-admin`.

When full path is turned off, the user will then be added on a local `mac-admin` group on the Mac. With Full path on, only the main group will be sent. Then it is required that the user is a member of `/mac-admin`. This is safer and more controllable.

