# Non-custodial wallet boundary

SVaultAI's wallet engine is non-custodial: the client creates or imports
wallet secret material, encrypts it locally, and stores only ciphertext through
the service.

## Signing boundary

- A seed, mnemonic, private key, spend key, view key, or wallet password is
  never an accepted backend transaction field.
- Reveal and send flows require an authorized, trusted client and explicit
  user confirmation.
- A signing key is decrypted and used on the client only for the requested
  operation.
- The client constructs and signs the transaction.
- The backend may validate policy and broadcast the already signed bytes to a
  configured RPC provider. It cannot produce a valid signature by itself.
- There is no automatic transaction execution. A server-side job, billing
  event, chat response, vault deletion, or operator action must not initiate a
  signing operation.

## Network observations

Public addresses, balances, transaction hashes, token contracts, and chain
activity are inherently public on supported public networks. RPC providers may
observe requests. This does not change the private-key boundary.

## Recovery consequence

Because the service is non-custodial, losing both the user-controlled unlock
material and any independent wallet backup can make funds inaccessible.
Support and operators cannot reconstruct a wallet private key.
