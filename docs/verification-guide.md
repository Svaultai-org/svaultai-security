# Independent verification guide

## Run the public checks

Requires Python 3.11 or newer and no third-party packages:

```shell
python -m unittest discover -s tests -v
```

The tests validate the machine-readable contract, reject server-side secret
fields, confirm explicit version/domain labels, and verify deterministic HKDF
and HMAC test vectors using Python's standard library.

## Review questions

An independent reviewer should verify these properties in a supplied build or
controlled source review:

1. Search every client API serialization point for the forbidden fields in
   `spec/security-contract.json`.
2. Confirm OPAQUE's export key is consumed only by client-side HKDF and is
   cleared with the rest of the active crypto context on logout.
3. Confirm the wrapped MVK can be decrypted only after a successful client
   OPAQUE flow.
4. Confirm record AAD includes crypto version, key domain, and record ID.
5. Confirm nonce generation uses a cryptographically secure source and never
   reuses a nonce for the same key.
6. Confirm wallet signing happens before the broadcast API call and that the
   request contains signed bytes, not a signing key.
7. Confirm no scheduler, webhook, AI action, delete flow, or operator endpoint
   invokes client signing.
8. Confirm logs redact authorization values and reject plaintext secret field
   names.

## What these checks cannot prove

Repository documents cannot prove that a deployed binary matches reviewed
source. Reproducible build publication, signed release provenance, runtime
inspection, and independent penetration testing are separate assurance layers.
