(introduced on version 0.52b)
# What this is 

Platform SSO's **web-based** authentication method does not only render the IdP's sign-in form at the login window. As Apple documents it, the web view also *"allows camera access for users to sign in by scanning a QR code"*, and the example Apple gives is exactly ours: *"a quick authentication method, for example for students logging in to classroom or kiosk Mac computers."*

The mechanics on Mac side are deliberately minimal:

- macOS scans using the built-in or attached camera **in a secure system process** and shares only the scanned code with the IdP.
- The IdP **treats the code as text**. It can represent a token, a URL, or whatever other factor the IdP requires.

That is the whole contract. The Mac scans a code and hands you a string. There is no format, no signature, no expiry and no security property attached to it — **everything the code means is defined by the IdP**. This extension defines one such meaning, in `PSSOBadgeAuthenticator`, and that is why the security section below is not boilerplate.


# Who it is for

The case for badges is narrow.

Younger pupils like kids in kindergarten cannot reasonably be asked to manage a username and a password. The password that satisfies your complexity policy is the password a seven-year-old cannot type, cannot remember, and will end up having written on the inside of a pencil case anyway. On a shared classroom Mac the practical alternatives are a shared generic account, which destroys any attribution, or a teacher typing credentials thirty times a morning.

A printed badge on a lanyard is a credential a small child can actually use: hold it up, you are signed in. Each pupil keeps their own account and their own files, and the login is attributable to them.

For everyone who *can* manage a password — older pupils, teachers, staff, anyone with administrative rights — use a password, Secure Enclave, or a smartcard. Badges are not a convenience feature for adults.

# Before you enable it: do a security assessment

**A QR badge is a bearer token printed on paper.** Please treat this section as a prerequisite rather than a footnote, because this extension gives you the mechanism and takes none of the risk decisions for you.

What that means in practice:

- **It copies perfectly, silently, and at a distance.** Anyone with a phone camera can photograph a badge from across the classroom. Unlike shoulder-surfing a password there is nothing to mistype and nothing to observe going wrong, and the pupil is by design holding the badge *up in the air facing a camera*.
- **Possession is authentication.** There is no PIN and no second factor. Scanning the badge signs the holder in as that pupil, as a first factor.
- **A copy is permanent until revoked.** A photographed badge keeps working for as long as that badge exists. Nothing about a stolen badge looks different from a legitimate one.
- **Physical tokens on children move around.** Lanyards get swapped, lent, lost and found.

None of this makes badges unusable. It makes them appropriate only where the blast radius is genuinely small. Work through at least the following before you roll this out, and write the answer down:

1. **What can the account actually reach?** Badge-reachable accounts should hold the pupil's own schoolwork and nothing else — no administrative rights, no access to other pupils' data, no staff systems.
2. **Which clients is the flow bound to?** Bind the badge authenticator to a dedicated flow on a dedicated client used by shared classroom Macs. It should not be reachable from flows that front anything sensitive. This is the single most effective control available to you.
3. **What is the reissue cadence?** Badges are cheap to reprint. Rotating per term or per year bounds how long a quietly photographed badge stays useful.
4. **How fast can a badge be revoked, and who can do it?** A teacher who sees a problem needs a path to `DELETE /badge/{credentialId}` that does not involve a ticket queue.
5. **Is brute force detection enabled on the realm?** The authenticator wires up Keycloak's lockout by hand, but none of it does anything if the realm-level feature is off.
6. **Does your institution require a formal risk assessment or DPIA for this?** You are deploying a weak authenticator for children's accounts. In most European institutions that is a conversation to have in advance rather than afterwards.

If the honest answer to (1) is "quite a lot", badges are the wrong tool for that population.

# How it works

1. The pupil lands on the login page at the login window. The badge form auto-starts a scan.
2. The page calls `window.apple.platformSSO.scanQR()`, which opens the camera in the secure system process and resolves with the decoded string. There is no QR library in the page, no `getUserMedia`, and no camera permission prompt.
3. The page checks the shape of the string and posts it as an ordinary form field named `badge`.
4. `PSSOBadgeAuthenticator` parses the payload, finds the user, checks the token, and signs them in.

In an ordinary browser nothing happens — the script checks for `window.apple.platformSSO`, stays inert if it is absent, and the pupil uses the "Sign in with a password instead" link.

## The badge payload

What is printed on the tag is a single string:

```
PSSO1.<base64url( {"u":"<keycloak user id>","s":<sequence>,"t":"<token>"} )>
```

- `u` is the Keycloak user id, not the username. It is already the indexed primary key, and a badge that falls on the floor does not announce whose it is.
- `s` is the badge sequence number, so a pupil can hold more than one badge and you can revoke just the lost one.
- `t` is 12 random bytes, base64url. Only its SHA-256 is stored, compared in constant time.

The `PSSO1.` prefix exists so the scanner can reject an unrelated QR code — a cereal box, a bus ticket — with a clear message instead of posting garbage at the login endpoint.

# Issuing a badge

Badges are issued out of band. Pupils do not self-enrol, and there is no required action.

As with the rest of the API, the call needs an `Authorization: Bearer {token}` issued for the `psso-admin` client with the `mac-admin` role.

```
POST /badgeissue
Content-Type: application/x-www-form-urlencoded

userId=<keycloak user id>
```

or

```
POST /badgeissue
Content-Type: application/x-www-form-urlencoded

username=<username>
```

The response:

```json
{
  "payload": "PSSO1.eyJ1IjoiODdmODg2ODktMzJmMy00ZGRlLWI2MjQtZTJlYmQ3ODcyZmZjIiwicyI6MSwidCI6ImVKaWxmdHdONHdma0NtY0MifQ",
  "sequence": 1,
  "userId": "87f88689-32f3-4dde-b624-e2ebd7872ffc",
  "username": "francis"
}
```

The sequence number is allocated automatically: highest existing badge plus one.

**This response is the only time the payload exists anywhere outside the printed tag.** Only its SHA-256 goes into the database, so a lost badge is reissued, never recovered.

## Printing the badge

Encode **only the value of the `payload` field**. Nothing else.

```bash
qrencode -o pupil1-badge.png -s 8 -l M \
  'PSSO1.eyJ1IjoiODdmODg2ODktMzJmMy00ZGRlLWI2MjQtZTJlYmQ3ODcyZmZjIiwicyI6MSwidCI6ImVKaWxmdHdONHdma0NtY0MifQ'
```

> **The most common mistake** is encoding the whole JSON response. The scanner requires the string to *begin* with `PSSO1.`, so a QR containing `{"payload":"PSSO1....","userId":...}` is rejected with *"That is not a sign-in badge"* — even though the payload inside it is perfectly valid. The `sequence`, `userId` and `username` fields are issuance metadata for whoever prints the tag; they are not part of the badge.

Error correction level `M` is a reasonable default. Badges get handled by children, so if you are laminating something small, `-l Q` buys more tolerance for scuffing at the cost of a denser code.

## Listing and revoking

```
GET    /badge?userId=<id>                   List a user's badges (no secret material)
DELETE /badge/{credentialId}?userId=<id>    Revoke one badge
```

`GET /badge` returns `credentialId`, `sequence`, `label`, `issuedBy` and `createdDate` per badge. The token hash never leaves the database.

Revoking one badge does not touch the pupil's other credentials. Badges also show up in the pupil's account console as "Platform SSO QR badge", where they are removable but not creatable.

# Adding the authenticator to a flow

The execution is called **Platform SSO QR badge form** (`psso-badge-authenticator`). It takes no configuration.

Put it as **Alternative**, *above* the username/password form, in the same sub-flow:

```
Browser flow
└── forms (Alternative)
    ├── Platform SSO QR badge form   ALTERNATIVE   ← first
    └── Username Password Form       ALTERNATIVE
```

<img width="1173" height="690" alt="Screenshot 2026-10-03 at 16 28 35" src="https://github.com/user-attachments/assets/240f9eb1-c3ae-4a79-93f8-df9b66761439" />


Order matters and it works. The badge authenticator is deliberately **not** a `CredentialValidator`, even though it validates a credential: when several `ALTERNATIVE` executions compete, `DefaultAuthenticationFlow` runs `createAuthenticationSelectionList(...).get(0)` rather than the one the admin put first, and with no user established yet `AuthenticationSelectionResolver` sorts every userless `CredentialValidator` *after* the ordinary authenticators. Had it been a `CredentialValidator`, the password form would have won every time regardless of where you put it. Staying a plain `Authenticator` keeps it in `nonCredentialExecutions`, which is in flow order.

A pupil who presses "Sign in with a password instead" gets `attempted()`, which hands the flow to the next alternative without recording anything against them.

As stressed in the security section above, and as with the other Platform SSO authenticators, use a **dedicated flow bound to the client** your shared classroom Macs use. The badge form should not appear anywhere else.

# Messages

The strings ship in the provider jar under `theme-resources/messages` and are merged into the active theme's bundle, so no theme change is needed. Override any of them in your own theme if the wording does not suit your pupils:

| Key | Default |
|---|---|
| `pssoBadgeTitle` | Sign in with your badge |
| `pssoBadgeInstruction` | Hold your badge up to the camera. |
| `pssoBadgeScanning` | Looking for your badge... |
| `pssoBadgeScanAgain` | Scan again |
| `pssoBadgeUsePassword` | Sign in with a password instead |
| `pssoBadgeRetry` | That did not work. … |
| `pssoBadgeUnrecognised` | That is not a sign-in badge. … |
| `pssoBadgeNoCamera` | The camera is not available on this Mac. … |
| `pssoBadgeCancelled` | Scanning stopped. … |
| `pssoBadgeTimeout` | The camera did not find a badge. … |
| `pssoBadgeError` | Something went wrong while scanning. … |
| `pssoBadgeInvalid` | We could not sign you in with that badge. Ask an adult for help. |
| `pssoBadgeLocked` | This account is locked for a while… |

`pssoBadgeInvalid` is deliberately identical for "unknown badge", "wrong token" and "disabled user". The login page is not the place to tell someone which one it was.

# What the implementation does for you

These are the properties the authenticator guarantees. They are not a substitute for the assessment above — they bound the online attack, not the photocopier.

- **96 bits of entropy.** The token is comparable to a random 15-character password with symbols, so guessing a valid badge is not a practical attack. At that size, stretching the hash buys nothing the entropy does not already give, so it is a plain SHA-256 compared with `MessageDigest.isEqual`.
- **Brute force is enforced by hand.** A custom authenticator gets none of Keycloak's protection for free, so this one sets `ATTEMPTED_USERNAME` before anything that can fail, calls `getDisabledByBruteForceEventError` explicitly, and uses `failureChallenge` — the only outcome besides `FAILED` that reaches the counter — for a wrong token. Again: this needs **Brute Force Detection enabled on the realm** to do anything at all.
- **A locked badge does not extend its own lockout.** An already-locked account gets `forceChallenge`, not `failureChallenge`, so a pupil waving a dead badge at the camera repeatedly does not keep pushing their own unlock time out.
- **Timing.** An unknown user id still spends the work a real validation would (`dummyHash`), so response time does not separate "no such user" from "wrong token".
- **A malformed QR costs nobody anything.** There is no user to attribute it to, so it is not counted — it just re-challenges.
- **Per-badge revocation.** The sequence number means losing one tag does not invalidate the pupil's other credentials.

# Troubleshooting

**"That is not a sign-in badge"** — the scanned string does not start with `PSSO1.`. Almost always the whole JSON response was encoded instead of just the `payload` field. Nothing reached the server, so there is nothing in the Keycloak log either.

**"We could not sign you in with that badge"** — the payload was well formed but rejected. Check the server log: the authenticator logs `badge rejected for <user> (sequence <n>)` at INFO. Usually the badge was revoked, or it is an older tag whose sequence no longer exists.

**"The camera is not available on this Mac"** — `window.apple.platformSSO` is missing or `scanQR` is not a function. The page is not running under Platform SSO web-based authentication. This is the one rejection that scanning again cannot fix, so the page hides "Scan again" and points at the password link instead.

**Nothing happens at all** — in an ordinary browser this is expected, per "How it works" above.

**The camera does not reopen after a failure** — by design. When the server rejected the last scan the page offers the button but does not reopen the camera by itself.

# References

- [Platform Single Sign-on for Mac — Apple Platform Deployment](https://support.apple.com/guide/deployment/platform-sso-for-mac-dep7bbb05313/web)
- [Single Sign-on security — Apple Platform Security](https://support.apple.com/guide/security/single-sign-on-security-sec0c87ccc6d/web)
