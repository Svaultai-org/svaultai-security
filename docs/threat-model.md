# Threat model

## Protected assets

- master vault keys and derived content keys
- decrypted credentials, files, memories, media, and identity records
- wallet seed/private-key material and signed-transaction authorization
- authentication sessions and trusted-device state
- encrypted records and their integrity

## Adversaries considered

- unauthenticated network attackers and automated abuse
- malicious or compromised authenticated sessions
- a database or object-storage reader
- a service operator attempting to recover private vault content
- an RPC provider observing public blockchain queries
- a malicious file, QR code, or transaction recipient input
- client-side malware, phishing, or a malicious extension

## Enforced boundaries

1. The server receives OPAQUE protocol messages, not the plaintext PIN.
2. The service stores a client-wrapped MVK and cannot unwrap it without the
   client-derived KEK.
3. V2 record payloads are authenticated ciphertext bound to version, domain,
   and record identity.
4. Wallet signing keys and recovery material are generated, decrypted, and
   used within the client boundary.
5. The backend can relay an already signed transaction only after an explicit
   user flow; it does not construct authorization from a stored private key.
6. Unknown crypto versions fail closed instead of silently using a legacy
   decrypt path.

## Residual risks

- A compromised client can capture plaintext and keys while unlocked.
- A malicious service release could target future client sessions; release
  integrity and independent build review reduce but do not erase this risk.
- An attacker with ciphertext can attempt offline analysis of metadata and
  may exploit a weak user PIN through protocol- or client-specific attacks.
- Public blockchains expose addresses and transactions by design.
- The service can deny availability, delete hosted ciphertext, or return stale
  data even when it cannot decrypt it. Backups and integrity monitoring remain
  necessary.
- Cryptographic implementation defects and supply-chain defects remain
  possible until independently audited.

## Out of scope for this publication

Commercial billing logic, AI orchestration, production deployment topology,
and provider credentials are excluded because they are not required to review
the client key-ownership contract.
