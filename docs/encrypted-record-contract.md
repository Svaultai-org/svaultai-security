# Encrypted V2 record contract

V2 records use explicit cryptographic versioning. `client_mvk_v2` means that
payload confidentiality and integrity are owned by the client. The server may
store and return the envelope but has no V2 decrypt or key-derivation API.

## Envelope fields

An envelope contains:

- an opaque record identifier
- `crypto_version`
- `cipher_suite`
- `key_domain`
- a fresh nonce
- ciphertext and authentication tag
- migration/verification state and safe timestamps
- optional non-sensitive blind indexes approved for that domain

It must not contain a plaintext PIN, MVK, derived key, wallet private key,
seed phrase, recovery phrase, or decrypted record field.

## Credential example

The credential V2 domain uses:

```text
K_domain = HKDF-SHA256(MVK, salt="",
  info="vaultai.credential.encryption.v2", L=32)
K_record = HKDF-SHA256(K_domain, salt=UTF8(record_id),
  info="vaultai.credential.record.v2", L=32)
AAD = UTF8("svaultai|client_mvk_v2|credential|" + record_id)
AES-256-GCM(K_record, random_96_bit_nonce, AAD, canonical_record_json)
```

The record identifier is bound into both key derivation and authenticated
additional data, so moving ciphertext to another identifier fails
authentication.

## Protected exact-match indexes

Approved exact-match fields can use a client-derived HMAC lookup token:

```text
K_lookup = HKDF-SHA256(MVK, salt="",
  info="vaultai.credential.lookup.v2", L=32)
token = HMAC-SHA256(K_lookup,
  UTF8(field + NUL + normalized_value))
```

For credentials, only service, username, and URL host are eligible. Passwords,
notes, custom fields, and TOTP secrets are not indexed. The client decrypts
opaque candidates and decides whether a match is real.

## Fail-closed behavior

- Unknown crypto versions are rejected.
- A V2 envelope is never silently decrypted by a legacy path.
- Every write uses a new nonce.
- Legacy records are not deleted until a client has written and verified the
  V2 envelope under an approved migration policy.
