# Security architecture

SVaultAI V2 separates authentication, encrypted storage, and wallet signing so
that control of the hosted service does not itself provide the keys needed to
decrypt a user's vault or sign a wallet transaction.

## Trust boundaries

```text
User-controlled client
  OPAQUE client, MVK, domain keys, plaintext, wallet signing keys
        |
        | TLS; opaque protocol messages and encrypted envelopes
        v
SVaultAI service
  OPAQUE server, authorization, opaque record persistence, signed-tx relay
        |
        +--> PostgreSQL/object storage: ciphertext and non-secret metadata
        +--> chain RPC: public reads and user-authorized signed transactions
```

The client is the cryptographic trust boundary. The service remains trusted
for availability, correct client delivery, access control, metadata handling,
and persistence. It is not entrusted with plaintext vault keys or wallet
signing keys.

## Key ownership

- A fresh random 256-bit master vault key (MVK) is created by the client.
- OPAQUE authenticates the user's PIN and yields a client export key.
- HKDF-SHA-256 with the label `vaultai.kek.v1` derives a key-encryption key
  from that export key.
- AES-256-GCM wraps the MVK on the client. The service stores the wrapped MVK,
  not the plaintext MVK or KEK.
- Domain and record keys are derived from the active MVK with fixed,
  versioned HKDF labels.
- Plaintext is decrypted only within an authorized client operation and is
  not a server-side data type for V2 records.

## Important limitations

Zero-knowledge storage does not eliminate all risk. A compromised client,
malicious browser extension, client-delivery compromise, active phishing,
weak PIN, or unlocked device can expose data while the client is using it.
Traffic timing, record sizes, public chain activity, account state, and the
minimum metadata needed to operate the service may remain observable.
