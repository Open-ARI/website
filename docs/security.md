# Cryptography and security

Reference Image signatures use composite ML-DSA-87 + RSA-3072-PSS-SHA512 from
IETF draft-ietf-lamps-pq-composite-sigs-13. The `openari-crypto` crate
implements it with the RustCrypto `ml-dsa` and `rsa` crates, passes the IETF
test vector, verifies a real Apple signature and certificate chain, and
performs public-key operations only.

The built-in trust anchor is the Apple Prove ML-DSA RSA Root CA G1 (SHA-256
`8d7224ae…8a5b`). Apple has not published it; it was recovered from the iOS
27.1 trust bundle by PPS Lab. Its fingerprint is pinned, its self-signature is
checked, and it can be replaced.

The root always comes from the configured trust anchors, never from the photo.
A file must carry exactly two certificates, a signer and an issuing CA, and the
issuing CA must be signed by the trusted root's key. This is a fixed chain check
for Reference Images, not a general certificate path validator.

The crate can also verify RFC 3161 timestamp tokens signed with ECDSA P-256,
against a certificate the caller supplies. Photo verification does not use this.

Parsers have fixed limits and are fuzzed. No external audit has occurred.

## More detail

- [Threat model](https://github.com/open-ari/open-ari-core/blob/main/docs/threat-model.md)
- [Verification policy](https://github.com/open-ari/open-ari-core/blob/main/docs/verification-policy.md)
- [Performance plan](https://github.com/open-ari/open-ari-core/blob/main/docs/performance.md)
- [Dependency review](https://github.com/open-ari/open-ari-core/blob/main/docs/dependencies.md)
- [Report a vulnerability privately](https://github.com/open-ari/open-ari-core/security/advisories/new)
