# OPAQUE authentication and key hierarchy

SVaultAI V2 uses OPAQUE as specified by RFC 9807. The implementation uses the
`opaque-ke` 4.x family with Ristretto255, SHA-512 Triple-DH, and Argon2id. Web
and native clients execute the client half; the server executes the server
half and stores the OPAQUE registration record and server setup material.

## Registration

1. The client creates a high-entropy opaque vault handle.
2. The client and server complete OPAQUE registration using the user's PIN.
3. The client receives an OPAQUE export key.
4. The client derives `KEK = HKDF-SHA-256(export_key, info="vaultai.kek.v1")`.
5. The client generates a random 32-byte MVK and wraps it with AES-256-GCM
   under the KEK.
6. Only the wrapped MVK, nonce, OPAQUE record, and required opaque/public
   metadata are stored by the service.

## Login

1. Client and server complete the multi-message OPAQUE login exchange.
2. An incorrect PIN fails the OPAQUE exchange without sending the PIN.
3. A successful client derives the same KEK from its export key.
4. The client unwraps the MVK locally and then derives domain keys.

OPAQUE server setup material authenticates protocol exchanges. It is not an
MVK escrow key and cannot decrypt V2 content records.

## Review checkpoints

- Client and server must use the same ciphersuite and identifier parameters.
- OPAQUE transient state must be short-lived and single-use.
- The export key and KEK must never be serialized into an API request or log.
- MVK wrapping must use a fresh 96-bit AES-GCM nonce.
- Domain labels are protocol constants and require a crypto-version change if
  semantics change.
