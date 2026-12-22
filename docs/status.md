# Compatibility and status

Last reviewed: 2026-12-22.

| Capability | Available |
| --- | --- |
| Offline verification of Reference Image JPEG exports (format 1.3) | Yes. Observed profile, cross-checked on a real iPhone 18 Pro file |
| Offline verification of Reference Image HEIC files (format 1.3) | Yes, unconfirmed: tested on synthetic files only; reports say `confirmed_on_real_files: false` |
| Detecting stripped Reference Images | Yes. Reason `reference_image_missing` when Apple's metadata shows one was removed |
| Revocation checking | No. Apple's revocation data is not available offline |
| Published conformance vectors | Yes, [ten synthetic files](https://github.com/open-ari/open-ari-core/tree/main/tests/vectors/reference-image) with expected results |
| Undeveloped DNG negatives | No |
| JPEG, TIFF/DNG, and ISOBMFF/HEIC structure listing | Yes; bounded and fuzzed |
| RFC 3161 timestamp token check (ECDSA P-256) | Library primitive, against a caller-supplied certificate |
| Versioned JSON reports | Verification schema 2, structure schema 1 |
| C interface | Experimental ABI 1 |
| Published language packages | No |
| Security audit | No |

## What a verified result means

`verified` under the default policy `openari.offline/1` means:

- the file carries an Apple Reference Image in the supported layout;
- Apple's hash over the embedded reference JPEG matches and its composite
  ML-DSA-87 + RSA-3072 signature is valid;
- the signer chains to the Apple Prove ML-DSA RSA Root CA G1, with every
  certificate valid at the signed development time.

It does not mean:

- **that the photo you see is unedited.** The signature covers a second,
  embedded reference image. Compare the two; `openari reference` extracts it.
- **that Apple has not revoked it.** Revocation is reported as `unavailable`.
  The strict policy, `openari.strict/1`, refuses to verify for this reason.
- that the scene is real or who took it.

A photo that once had a Reference Image but lost it, for example after a
messaging app re-encoded it, is reported as `reference_image_missing`. That
is common and is not evidence of forgery; ask for the original file.

## Where the format comes from

Apple has [described the design](https://security.apple.com/blog/apple-reference-image/)
but not published a file format, certificates, or revocation data. On
2026-11-02 the Privacy Preserving Systems Lab at the University of Toronto
[published the format](https://pps-lab.com/blog/verifying-apple-reference-image/)
from reverse engineering iOS 27, along with an open-source verifier,
[`reference-image`](https://github.com/pps-lab/reference-image-verifier-js).
OpenARI implements the format independently. On a real iPhone 18 Pro file
both verifiers compute the same signed byte ranges and hash and reach the
same result.

For a one-off check in a browser, PPS Lab's
[web verifier](https://vari.pps-lab.com) works well. OpenARI is a Rust engine
with a C interface, for services and pipelines that verify uploads in other
languages and need bounded parsing and per-check reports.

HEIC handling follows PPS Lab's description and has not yet been checked on
a real Apple HEIC. A mistake there can only make a genuine file fail to
verify, never make a forged one pass, because the signature covers the exact
bytes of the extracted reference image.

Because the format is reverse-engineered, a new iOS release could change it.
Unknown versions are reported as `unsupported_evidence`, never as verified.
The [format evidence register](https://github.com/open-ari/open-ari-core/blob/main/docs/format-status.md)
lists every source with its date and confidence.
