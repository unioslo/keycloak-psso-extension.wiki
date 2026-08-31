# Submitting Card Credentials to `/psso/cardenroll`

This page documents the enrollment contract the extension exposes, so that an
organization can register a card credential with Keycloak for purposes of using the Aliro protocol (tap to login) or plain PIV smartcard.

If you can produce the fields below
and hold a user access token, you can enroll a card from any language or tool.

The same contract serves **both** carriers — Apple Wallet passes (Aliro protocol) and a
card exposing a PIV slot. The only differences are *where the key is generated*
and *how you name the card*; the HTTP request is identical. See
[PIV vs Aliro](#piv-vs-aliro-what-actually-differs).

---

## Where this fits

Platform SSO login has the card sign an assertion; Keycloak verifies it against
the public key it holds **for that user**. Enrollment is the step that puts that
public key on file. Until a card is enrolled, PSSO gets as far as presenting the
assertion and then fails — the IdP has no key to check it against.

Enrollment is therefore: *prove who you are (access token) + hand over your
card's public key + prove the key came from a card your organization issued
(issuer signature)*.

---

## The endpoint

```
POST {realm-base}/psso/cardenroll
Content-Type: application/x-www-form-urlencoded
```

`{realm-base}` is your realm's issuer URL, e.g.
`https://sso.example.org/realms/employees`.

### Request fields (form-encoded)

| field             | required | what it is |
|-------------------|:--------:|------------|
| `accessToken`     | yes      | The **enrolling user's** OAuth access token. The server derives the identity from this — see [Why the access token](#why-the-access-token-is-required). |
| `nonce`           | yes\*    | Freshness value from [`/psso/nonce`](#getting-a-nonce). \*Enforced only if the deployment is configured to require it; send it anyway. |
| `userKey`         | yes      | The credential's **public key**, in the wire form your realm stores (see [userKey formats](#userkey-formats)). Sent **verbatim** — the issuer signature covers this exact string. |
| `userKeyId`       | yes      | The key id (`kid`) — see [Deriving the kid](#deriving-the-kid). This is what the IdP resolves a login assertion against. |
| `cardSerial`      | yes      | A stable identifier for this credential on this chip — see [cardSerial](#cardserial). |
| `issuedAt`        | yes      | Issuance timestamp, ISO-8601 UTC (e.g. `2026-08-31T09:19:13Z`). Part of the signed statement. |
| `generation`      | yes      | Monotonic re-issue counter, as a string (`"1"`, `"2"`, …). Lets a re-issue replace the prior credential instead of adding a second. |
| `issuerSignature` | yes      | Base64 ECDSA-P256/SHA-256 signature over the [issuance statement](#the-issuance-statement), made with your issuer signing key. |
| `issuerKeyId`     | yes      | The `kid` of the **issuer signing** public key, derived the same way as `userKeyId`. Lets the server pick the right pinned key when issuer keys are rotated. |

There is deliberately **no `username` field** — see
[Why the access token](#why-the-access-token-is-required).

### Request headers

| header              | value |
|---------------------|-------|
| `client-request-id` | A fresh UUID per request. Echo the same value to `/psso/nonce`. |

### Getting a nonce

```
POST {realm-base}/psso/nonce
Content-Type: application/x-www-form-urlencoded

grant_type=srv_challenge&client-request-id={uuid}
```

Also send `client-request-id: {uuid}` as a header. The response carries the
nonce as JSON (`{"Nonce": "..."}`) or as a bare string, depending on version;
accept either. This mirrors what the macOS PSSO client sends, because the same
endpoint answers both.

---

## The issuance statement

The server does not trust the fields blindly. It **rebuilds** a canonical
statement and verifies `issuerSignature` over it with a **pinned** issuer public
key. The statement is seven lines, `\n`-separated, **no trailing newline**:

```
aliro-issuance-v1
{cardSerial}
{username}
{userKeyId}
{userKey}
{issuedAt}
{generation}
```

- Line 1 is a fixed version tag.
- Line 3, `{username}`, is **supplied by the server from the access token**, not
  by you. This is the crux of the security model (below).
- Every other line is the corresponding request field, byte-for-byte.

**Signing (issuer side):** ECDSA over the NIST **P-256** curve with **SHA-256**,
DER-encoded signature, then Base64. No field may contain a newline.

> ⚠️ **Constraint for your issuer:** because the server injects the username from
> the token, the username you signed into the statement at issuance **must equal
> the identity the access token resolves to** (the realm's `preferred_username`).
> If they differ, verification fails. Sign the statement for the person who will
> enroll the card.

The statement signature is your **provenance / attestation substitute**: it lets
the endpoint distinguish a key generated on a card your org issued from one made
with `openssl ecparam` on a laptop. It is separate from, and in addition to, the
access-token identity check.

Add the issuer public key under the Platform Single Sign-on preferences on Keycloak: 

<img width="1091" height="712" alt="image" src="https://github.com/user-attachments/assets/2270b0c5-a8ae-4c3f-be5e-e7bc800ddafa" />


---

## Field construction details

### userKey formats

`userKey` must match the form your realm already stores for its other PSSO
credentials (e.g. Secure Enclave enrollments). The credential public key is an
uncompressed P-256 point `04 || X || Y` (65 bytes); the common encodings are:

- **JWK** (default): a JSON string
  `{"kty":"EC","crv":"P-256","kid":"…","x":"…","y":"…"}`, where `x` and `y` are
  the base64url (unpadded) 32-byte coordinates.
- **hex**: the 130-hex-char uppercase `04XXXX…YYYY`.
- **spki**: Base64 of the DER `SubjectPublicKeyInfo`. For P-256 this is the fixed
  26-byte prefix `3059301306072A8648CE3D020106082A8648CE3D030107034200` followed
  by the 65-byte point.

Whatever you choose, send it **verbatim** and sign that same string as line 5.

### Deriving the kid

```
kid = Base64( SHA-256( 04 || X || Y ) )
```

i.e. SHA-256 over the raw 65-byte uncompressed point, then **standard** Base64
(padded, single line — 44 characters ending in `=`). `issuerKeyId` is the same
function applied to the issuer signing key's public point.

The `kid` is the only durable link between a tap and a person: the assertion is
signed by a key that exists only on the card, and the IdP's record of
"this kid belongs to this user" is the binding.

### cardSerial

`cardSerial` is the upsert key: `/psso/cardenroll` **replaces** any stored
credential with the same `cardSerial` for the user, rather than accumulating a
second one. Two rules follow:

1. **Stable across re-issue.** It must survive re-personalization (which changes
   the `kid`). Derive it from something burned into the chip — e.g. the
   GlobalPlatform CPLC (`IC fabricator‖IC type‖IC serial‖IC batch`) — not from
   the key.
2. **Unique per (chip, carrier).** One chip can carry both an Aliro credential
   and a PIV credential, and they report the same chip identity. Give each a
   distinct `cardSerial` — we suffix a carrier tag, e.g.
   `CPLC:1234…:ALIRO` and `CPLC:1234…:PIV9A` — or each enrollment silently evicts
   the other. If your realm uses a `cardSerialPrefixes` allow-list, note it is a
   `startsWith` test, so a suffix like `:ALIRO` still matches a `CPLC:` prefix.

---

## Why the access token is required

Enrollment plants a **durable login credential** for a user. The endpoint takes
the user's identity **from the validated access token** and never from a
client-supplied username. That is what makes it safe **self-service**:

- **Identity binding.** A user authenticates (proves who they are via OAuth) and
  enrolls *their own* card. Nobody can enroll a card onto someone else's account,
  because the account is whoever the token belongs to.
- **No replay across accounts.** The username is omitted from the request and
  injected server-side into the statement before signature verification, so a
  statement issued for person A cannot be replayed onto person B's account.
- **Two independent checks.** The access token answers *"who is enrolling?"*; the
  `issuerSignature` answers *"did this key come from a card we issued?"*. Neither
  alone is sufficient — a stolen token still can't plant a laptop-made key, and a
  valid issuer statement still can't be enrolled onto an account you can't
  authenticate as.

Recommended hardening (what our reference client does, and what you should
consider):

- **Force fresh authentication** at enrollment (`prompt=login`, `max_age=0`) so a
  long-lived SSO session can't silently plant a credential.
- **Use a dedicated OAuth client** for enrollment, separate from the PSSO login
  client, so a token leaked from an ordinary login cannot drive `/cardenroll`.

### This is policy, not protocol — it can change

Requiring the *end user's* token is a deliberate choice for a self-service flow.
The contract does not force it, and a deployment can evolve, for example:

- **Admin-mediated / help-desk enrollment** — an operator's token plus an
  explicit subject, for issuing cards on someone's behalf.
- **Service-account / bulk enrollment** — a trusted back-office client enrolls
  many cards, with the identity carried some other way.
- **Different attestation** — replacing or supplementing the issuer-signature
  check with hardware attestation, if your cards can provide it.

If you change who must present a token, remember to change **how the username
reaches line 3 of the statement** accordingly, since that binding is the part
that prevents cross-account misuse.

---

## PIV vs Aliro: what actually differs

The enrollment request is **the same** for both. Only these differ, and both are
resolved *before* you build the request:

| | Aliro applet | PIV slot |
|---|---|---|
| Key origin | Generated on-card by the applet; public half returned. | Generated in a PIV slot (e.g. 9A); read the public key from the slot's certificate. |
| Curve | P-256 (required). | P-256 (required — an RSA slot key **cannot** be enrolled; the assertion check is ECDSA over P-256). |
| `cardSerial` suffix | e.g. `:ALIRO` | e.g. `:PIV9A` (per slot) |
| Everything else | identical | identical |

So an agnostic integration is: *obtain a P-256 public key from wherever the
private key lives, name the card, sign the statement, POST the fields.* The IdP
neither knows nor cares which carrier produced the key.

> Note (macOS/PIV): for the card to *pair* on macOS, the PIV card must also carry
> a Key Management key in slot **9D** in addition to the authentication key in
> 9A. That's a macOS pairing requirement, unrelated to this endpoint — the
> credential you enroll here is the 9A key.

---

## Worked example (curl)

```bash
ISSUER="https://sso.example.org/realms/employees"
CRID="$(uuidgen)"

# 1) nonce
NONCE="$(curl -sS -X POST "$ISSUER/psso/nonce" \
  -H "client-request-id: $CRID" \
  --data-urlencode "grant_type=srv_challenge" \
  --data-urlencode "client-request-id=$CRID" \
  | sed -nE 's/.*"[Nn]once" *: *"([^"]+)".*/\1/p')"

# 2) enroll (fields prepared beforehand: $ACCESS_TOKEN, $USER_KEY, $KID,
#    $CARD_SERIAL, $ISSUED_AT, $GEN, $ISSUER_SIG, $ISSUER_KID)
curl -sS -X POST "$ISSUER/psso/cardenroll" \
  -H "client-request-id: $CRID" \
  --data-urlencode "accessToken=$ACCESS_TOKEN" \
  --data-urlencode "nonce=$NONCE" \
  --data-urlencode "userKey=$USER_KEY" \
  --data-urlencode "userKeyId=$KID" \
  --data-urlencode "cardSerial=$CARD_SERIAL" \
  --data-urlencode "issuedAt=$ISSUED_AT" \
  --data-urlencode "generation=$GEN" \
  --data-urlencode "issuerSignature=$ISSUER_SIG" \
  --data-urlencode "issuerKeyId=$ISSUER_KID"
```

### Building the issuer signature (reference)

```bash
# $USERNAME must equal the preferred_username the access token resolves to.
STMT="$(printf 'aliro-issuance-v1\n%s\n%s\n%s\n%s\n%s\n%s' \
  "$CARD_SERIAL" "$USERNAME" "$KID" "$USER_KEY" "$ISSUED_AT" "$GEN")"

ISSUER_SIG="$(printf '%s' "$STMT" \
  | openssl dgst -sha256 -sign issuer.key | openssl base64 -A)"
```

---

## Responses and troubleshooting

- **Success:** the credential is stored (or replaced, on a matching
  `cardSerial`). The user's next tap verifies against it.
- **Statement fails verification:** most often the signed `{username}` doesn't
  match the token identity, `userKey` was re-encoded rather than sent verbatim,
  or `issuerKeyId` points at a key the realm hasn't pinned.
- **Wrong curve:** an RSA or non-P-256 key is rejected — the login-assertion
  check is ECDSA over P-256.
- **Missing nonce parameters:** `/psso/nonce` needs both `grant_type` and
  `client-request-id`; send the header too.
- **Credential silently disappears later:** two credentials sharing a
  `cardSerial` evict each other — give each carrier/slot a distinct serial.


