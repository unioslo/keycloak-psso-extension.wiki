# Delivering a Kerberos TGT with the Platform SSO login response

Apple's Platform SSO can carry a Kerberos ticket-granting ticket (TGT) **inside the
login response**, next to the SSO tokens. macOS imports it into the native
(Heimdal) credential cache, so after a Platform SSO login the Mac already holds a
usable TGT — no separate `kinit`, no second password prompt. The Kerberos SSO
extension can then pick it up (`usePlatformSSOTGT`).

This page explains how to enable that with this extension, against **FreeIPA**
(fully supported) and **Active Directory** (password flow should work; the
the passwordless flow needs one extra component — see [Active Directory](#active-directory)).

---

## Where this fits

The extension already issues the SSO tokens. When Kerberos is enabled, it *also*
obtains a TGT from your KDC on the user's behalf and adds it to the login
response as a sub-dictionary. The companion
[SSO extension](https://github.com/unioslo/weblogin-mac-sso-extension) maps that
sub-dictionary into the credential cache.

The hard part is that Keycloak must be able to **decrypt the KDC's reply**, which
means it needs something the KDC accepts as proof of the user's identity. There
are two ways it gets that, chosen automatically per login:

| Login carries… | Method | Works on |
|---|---|---|
| a **password** (the PSSO password flow) | ordinary AS-REQ with pre-authentication | FreeIPA, AD |
| **no password** (Secure Enclave, refresh, OIDC) | **PKINIT** with a short-lived certificate | FreeIPA and AD (AD needs the enrollment-agent service) |

The passwordless path is the important one, because Secure Enclave is Apple's
recommended registration method and never sends a password. For it, Keycloak
mints a very short-lived X.509 certificate for the user and authenticates to the
KDC with PKINIT.

Nothing is persisted: the ticket is fetched fresh for each login response and
travels inside the device-bound JWE.

---

## The two directions of trust

PKINIT is mutually authenticated. Keep these two directions straight — almost
every setup problem is one of them being half-configured:

1. **The KDC must trust Keycloak's client certificates.** Keycloak signs the
   per-login certificate with a CA; that CA has to be trusted by the KDC for
   PKINIT, and a mapping rule decides which principals such a certificate may
   represent.
2. **Keycloak must trust the KDC's reply.** The KDC signs its part of the
   Diffie-Hellman exchange with its own KDC certificate; Keycloak verifies that
   signature against a trust anchor you provide (`kerberosKdcAnchors`).

The password flow only needs the password to be valid — neither CA is involved.

---

## Keycloak configuration (all directories)

On your realm's **Platform Single Sign-on** tab (Realm settings), the Kerberos
section:

| Setting | Meaning |
|---|---|
| `Issue Kerberos TGT` | Master switch. |
| `Kerberos realm` | Upper-case realm, e.g. `EXAMPLE.ORG`. |
| `KDC hosts` | Comma-separated `host[:port]`, tried in order. Port defaults to 88. Contacted over **TCP** (a TGT with a PAC usually exceeds a UDP datagram). |
| `PKINIT certificate source` | `local-ca` (FreeIPA — Keycloak mints certificates) or `agent-service` (Active Directory — an enrollment agent obtains them from AD CS). |
| `Expected KDC certificate hostname` | Only when `KDC hosts` holds an IP. An AD KDC certificate has dNSName entries and no pkinit SAN, so nothing can match an IP; set the name the certificate carries. FreeIPA rarely needs this. |
| `Enrollment agent service URL` / `client certificate` / `client key` / `server CA` | The `agent-service` source only. |
| `Registration methods receiving a TGT` | *(removed — the method is decided per request now; ignore if you see a stale value.)* |
| `Principal user attribute` | User attribute holding the Kerberos principal. Empty = username. The realm is appended if the value has no `@`. |
| `Ticket key path` | Key in the response holding the ticket. **Must match** `ticketKeyPath` in the SSO extension's mapping. Default `login_tgt`. |
| `Require claim or scope to issue a TGT` | Optional opt-in — see [Gating per machine](#gating-per-machine). Empty = always attempt. |
| `PKINIT CA certificate` | PEM of the CA that mints per-login client certs. *(Passwordless flow only.)* |
| `PKINIT CA private key` | PEM key for that CA. Paste the full PEM, or a `${vault.key}` reference. *(Passwordless flow only.)* |
| `KDC trust anchors` | PEM bundle used to verify the KDC's signed reply. *(Passwordless flow only.)* |
| `PKINIT certificate lifetime (seconds)` | Validity of each per-login cert. Default 60. |
| `AS-REP key mode` | Leave `session-key` unless a Mac rejects the ticket. |
| `On TGT failure` | `ignore` (default — a KDC outage degrades to "SSO works, no ticket") or `fail` (reject the login). Keep `ignore` unless you have a reason not to. |

For the **password flow only**, you need just the first block (switch, realm,
KDC hosts). The PKINIT CA fields activate the passwordless flow and are only read
when a login arrives without a password.

> **Treat the PKINIT CA private key as highly sensitive.** It can mint a
> certificate for any principal your mapping rule matches. Use the Keycloak
> vault in production (`${vault.kerberos-pkinit-ca-key}`) rather than pasting it,
> and keep the CA dedicated to this purpose.

---

## FreeIPA

Both flows work. The password flow needs none of the PKI steps —
just the realm and KDC hosts. The rest of this section sets up **PKINIT** for
passwordless logins.

### 1. Create a dedicated PKINIT CA

A small CA used for nothing else. On any machine with `openssl`:

```bash
openssl req -x509 -newkey rsa:3072 -nodes -days 3650 \
  -subj "/O=EXAMPLE.ORG/CN=Keycloak PSSO PKINIT CA" \
  -keyout psso-pkinit-ca.key -out psso-pkinit-ca.pem
```

`-nodes` produces an **unencrypted** key — required, the extension rejects a
password-protected key.

### 2. Trust that CA on the KDC

`ipa-cacert-manage install` stores the CA in IPA's shared directory (it
replicates to all nodes automatically). `ipa-certupdate` then writes it into each
host's local files and restarts the KDC — and **it is per-host**, so you must run
it on **every** IPA server a login could reach, not just the first:

```bash
# once, on any IPA server:
sudo ipa-cacert-manage install psso-pkinit-ca.pem -n keycloak-psso-pkinit

# then on EVERY IPA server (primary and each replica):
sudo ipa-certupdate
```

Verify the CA landed in the KDC's client-trust bundle on each node:

```bash
sudo openssl crl2pkcs7 -nocrl -certfile /var/kerberos/krb5kdc/cacert.pem \
  | openssl pkcs7 -print_certs -noout | grep subject
```

You should see `CN=Keycloak PSSO PKINIT CA` alongside the IPA CA.

### 3. Add a certificate mapping rule

This maps a Keycloak-issued certificate to the principal it represents, and
scopes which issuer is accepted. Authenticate as `admin` first (no `sudo` — the
`ipa` CLI uses your Kerberos ticket, and `sudo` would use root's empty cache):

```bash
kinit admin
ipa certmaprule-add psso-keycloak \
  --matchrule '<ISSUER>CN=Keycloak PSSO PKINIT CA,O=EXAMPLE.ORG' \
  --maprule '(krbprincipalname={subject_principal})'
```

The issuer string must match your CA's subject DN exactly. Consider tightening
`--maprule` with an additional filter (e.g. group membership) so only your PSSO
population can be represented.

> The KDC caches certmap rules for **5 minutes**. When adding or changing a rule,
> `sudo systemctl restart krb5kdc` on the relevant node to test immediately.

### 4. Find the KDC trust anchor

This is the reverse direction — what *Keycloak* trusts. On FreeIPA the KDC's
PKINIT certificate (`pkinit_identity` in `/var/kerberos/krb5kdc/kdc.conf`) is
typically **self-signed, per host**:

```bash
sudo grep -i pkinit_identity /var/kerberos/krb5kdc/kdc.conf
sudo openssl verify -CAfile /etc/ipa/ca.crt /var/kerberos/krb5kdc/kdc.crt
```

- If `openssl verify` says **OK**, the KDC cert is issued by the IPA CA — use
  `/etc/ipa/ca.crt` as your anchor (one cert covers every replica).
- If it says **`self-signed certificate`** (error 18), the anchor is the KDC
  cert **itself**, and each replica has its own. Collect the `kdc.crt` from every
  node you list in `KDC hosts`:

```bash
sudo cat /var/kerberos/krb5kdc/kdc.crt   # run on each KDC node
```

Paste the certificate(s) into `KDC trust anchors`. The field accepts a
**concatenated PEM bundle**, so include every reachable KDC's cert, one after the
other. A reply validates if it chains to any anchor in the bundle.

> **Rule of thumb for replicas:** for every host in `KDC hosts`, that host must
> trust your client CA (step 2 run there) **and** its KDC certificate must be in
> `KDC trust anchors` (step 4). Two directions, per node. With self-signed KDC
> certs there is no shared issuer to collapse them — if that becomes unwieldy at
> scale, reconfigure FreeIPA to issue KDC certs from the IPA CA and anchor the
> IPA CA alone.

### 5. Fill in the Keycloak fields

- `PKINIT CA certificate` ← `psso-pkinit-ca.pem`
- `PKINIT CA private key` ← `psso-pkinit-ca.key` (or a vault reference)
- `KDC trust anchors` ← the cert(s) from step 4

Then log in from a Secure Enclave device. Success looks like this in the Keycloak
log:

```
User <user> on device <serial> received a Kerberos TGT for EXAMPLE.ORG via pkinit/local-ca.
```

---

## Active Directory

Both flows work. The passwordless flow needs one extra component — a small Windows
**enrollment-agent service** — for a reason worth understanding before you start.

FreeIPA lets you scope a PKINIT CA **at the KDC**, with a certmap rule. Active Directory cannot:
a CA in AD's **NTAuth** store can authenticate *any* principal in the forest, with no per-user or
per-group narrowing. So instead of trusting a Keycloak-held CA forest-wide, this design mirrors
VMware/Omnissa **TrueSSO** — a domain-joined service holds an *enrollment agent* certificate and
asks your existing **AD CS** to issue a short-lived logon certificate **on the user's behalf**,
scoped by AD CS's native *Restricted Enrollment Agent* feature. Keycloak generates the key pair
and CSR, so the user's private key never leaves Keycloak, and AD CS adds the SID extension
required by KB5014754 automatically.

> **Never** shortcut this by adding a Keycloak-held CA to AD's NTAuth store. That grants
> forest-wide impersonation, and avoiding it is the entire reason the agent exists.

**Password flow only?** You need none of the below — just set `Kerberos realm` and `KDC hosts`.

### 1. Deploy the enrollment-agent service

Get it from **[psso-ad-kerberos](https://github.com/unioslo/psso-ad-kerberos)** and follow that
repo's README. It runs on a **domain-joined Windows server** — not a domain controller — and
needs network access to the CA. Nothing is installed on your AD or CA servers.

### 2. Create two certificate templates

In `certtmpl.msc`, as a CA administrator:

**Enrollment agent template** — duplicate *Enrollment Agent*; on *Security* grant the agent
service's account **Read + Enroll**. Publish it, then enroll the certificate for that account and
note its SHA-1 thumbprint.

**Logon template** — duplicate *Smartcard Logon*:

| Setting | Value |
|---|---|
| *Issuance Requirements* | **1 authorized signature**, policy type *Application policy*, policy **Certificate Request Agent** |
| *Subject Name* | **Build from Active Directory** — see the warning below |
| *Security* | your PSSO user group: **Read + Enroll** (the *target* user needs Enroll, not the agent) |
| *General* | short validity; it only needs to outlive one AS exchange |
| *Extensions* | confirm **Smart Card Logon** is present |

Publish both: `certsrv.msc` → Certificate Templates → New → Certificate Template to Issue.

> **Do not select "Supply in the request" on the logon template.** AD CS will issue happily but
> **omit the SID extension**, and the DC then rejects the certificate for PKINIT under KB5014754
> strong-mapping enforcement. Letting AD CS build the subject from the account also means the
> requester cannot dictate its own identity — the CSR still supplies the key.

### 3. Restrict the enrollment agent

`certsrv.msc` → CA Properties → **Enrollment Agents** → *Restrict enrollment agents*. Add the
agent's account, limit **Certificate Templates** to the logon template, and limit **Permissions**
to your PSSO user group.

> Ticking the box inserts a default **`Everyone / Everyone`** row. **Delete it** — while it is
> present nothing is actually restricted, and the agent can enroll on behalf of any user with
> Enroll rights.

### 4. Give the DC a KDC certificate

PKINIT requires the domain controller to hold a certificate with the **KDC Authentication** EKU
(`1.3.6.1.5.2.3.5`). The legacy *Domain Controller* template does **not** provide it. Enroll from
the **Kerberos Authentication** template:

```powershell
Get-Certificate -Template KerberosAuthentication -CertStoreLocation Cert:\LocalMachine\My
```

Missing this produces failures that look like a bug in the IdP rather than a missing certificate.

### 5. Certificates for Keycloak

Three PEMs:

| Keycloak field | What |
|---|---|
| `Enrollment agent client certificate` / `…client key` | Keycloak's mTLS identity to the agent. Issue it from a template with the **Client Authentication** EKU; pin its thumbprint in the agent's `AllowedClientThumbprints`. |
| `Enrollment agent server CA` | the CA that issued the agent's TLS certificate |
| `KDC trust anchors` | the CA that issued the DC's Kerberos Authentication certificate |

On a single-CA deployment the last two are the same file. Ideally Keycloak generates its own key
and CSR so the private key never exists elsewhere.

### 6. Fill in the Keycloak fields

| Field | Example |
|---|---|
| `PKINIT certificate source` | `agent-service` |
| `Kerberos realm` | `AD.EXAMPLE.COM` |
| `KDC hosts` | `10.0.0.10` *(or the DC's FQDN)* |
| `Expected KDC certificate hostname` | `dc01.ad.example.com` — **required if `KDC hosts` is an IP** |
| `Enrollment agent service URL` | `https://agent.ad.example.com:8443/issue` |

Leave the two *PKINIT CA* fields empty; those are the FreeIPA path.

> **Connecting by IP?** An AD KDC certificate carries only dNSName entries and no pkinit SAN, so
> nothing in it can match an IP — set **`Expected KDC certificate hostname`** to a name the
> certificate actually carries. The agent's own TLS certificate likewise needs an `IP Address`
> SAN if you address it by IP. (FreeIPA differs: its pkinit SAN matches on the realm, so a bare
> IP works there.)

### Known limitation: guest accounts

A macOS **guest / temporary** account using a non-password login does not receive a ticket on the
*first* login after a restart; later authentications do. macOS fails to decrypt its own pending
SSO tokens before any Kerberos processing occurs, so the ticket is never examined. Normal
accounts are unaffected. This is a macOS issue and has been reported to Apple — no IdP-side
configuration changes it.

---

## The SSO extension side (required)

A TGT in the login response is **silently ignored** unless the companion SSO
extension declares `kerberosTicketMappings` on its
`ASAuthorizationProviderExtensionLoginConfiguration`. The key names must match
what this extension emits:

```swift
let tgt = ASAuthorizationProviderExtensionKerberosMapping()
tgt.ticketKeyPath            = "login_tgt"          // = your "Ticket key path"
tgt.clientNameKeyName        = "clientName"
tgt.realmKeyName             = "realm"
tgt.serviceNameKeyName       = "serviceName"
tgt.encryptionKeyTypeKeyName = "encryptionKeyType"
tgt.sessionKeyKeyName        = "sessionKey"
tgt.messageBufferKeyName     = "messageBuffer"
loginConfiguration.kerberosTicketMappings = [tgt]
```

If you also deploy Apple's Kerberos SSO extension alongside PSSO, set
`usePlatformSSOTGT = true` (matching realm) and `syncLocalPassword = false`.

---

## Gating per machine

By default a TGT is attempted on every eligible login. If you set **Require claim
or scope to issue a TGT** (e.g. `fetch_kerberos_tgt`), the ticket is only fetched
when the Mac sends that name — either as a custom login-request claim or as an
extra scope:

```swift
loginConfiguration.setCustomLoginRequestBodyClaims(["fetch_kerberos_tgt": true])
// or:
loginConfiguration.additionalScopes = "fetch_kerberos_tgt"
```

Drive that from an MDM `ExtensionData` key so Kerberos is enabled only for
machines that can actually reach the KDC. This also spares off-domain Macs the
KDC connection timeout on every login.

This is a **deployment control, not a security boundary** — the assertion is
device-signed, so an unenrolled device cannot forge the claim, but any enrolled
device could ask. Restrict *who* may obtain tickets with the certmap rule (or
server-side policy), not with this flag.

---

## Verifying on the Mac

```bash
app-sso platform -s          # look for kerberosStatus: importSuccessful = true
klist                        # the TGT should be present (run in the GUI session)
```

A ticket merely *appearing* only proves the response parsed. To prove the session
key is genuinely correct, exercise it with a service-ticket request
(`kvno <some-SPN>` on Linux; on macOS use the Ticket Viewer or an app that
performs GSSAPI). A successful TGS request means the KDC accepts the ticket.

---

## Troubleshooting

Enable DEBUG on `no.uio.keycloak.psso.kerberos` for the full exchange detail
(etype, per-step progress, and raw bytes of any undecodable KDC response). By
default only a single INFO line per successful ticket, plus WARN/ERROR on
problems, is logged.

| Symptom | Likely cause |
|---|---|
| No Kerberos lines at all | `Issue Kerberos TGT` off, or realm/KDC hosts blank. |
| `No password … and PKINIT is not configured` | A passwordless login arrived but the PKINIT CA fields are empty. |
| `KDC_ERR_C_PRINCIPAL_UNKNOWN` | Realm or principal wrong — check `Kerberos realm` and `Principal user attribute`. |
| `KDC_ERR_PREAUTH_FAILED` (password flow) | Password doesn't match the KDC's, or the KDC advertises only encryption types the library can't use. |
| `KDC_ERR_CLIENT_NOT_TRUSTED` (PKINIT) | Client CA not trusted on that KDC node — rerun `ipa-certupdate` there. |
| `Could not verify the KDC's PKINIT reply` | Wrong/missing `KDC trust anchors` — must be the cert that signs *this* KDC's replies. |
| Ticket fetched but not imported on the Mac | `kerberosTicketMappings` missing or key names mismatched in the SSO extension. |
| `Denied by Policy Module` (AD) | The requester does not exist in AD, or lacks **Enroll** on the logon template (check the PSSO group). |
| Issued certificate has no SID extension (AD) | The logon template uses *Supply in the request*; switch to building the subject from AD. |
| `KRB_AP_ERR_SKEW` | Genuine clock drift. Compare using `[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()` — PowerShell 5.1's `Get-Date -UFormat %s` reports **local** time as epoch and will hide a whole-hour offset. |
| Guest account gets no ticket on first login after restart | Known macOS issue; see [Known limitation](#known-limitation-guest-accounts). |

Reading the Mac side: `Mapping Kerberos TGT for login_tgt` followed by `TGT mapping not found`
means the login response contained **no ticket** — look at the IdP, not macOS. If a ticket is
present you see `Importing Kerberos TGT for <REALM>` and then either success or a Heimdal error.

On the KDC, `/var/log/krb5kdc.log` shows certauth plugin activity and the certmap
filter. On the Mac, capture `log stream --level debug --predicate 'process ==
"AppSSOAgent" OR subsystem BEGINSWITH "com.apple.Heimdal"'` **during** the login —
import errors are not retrievable afterward with `log show`.
