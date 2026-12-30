# Image uploads

A server can check Reference Images as they are uploaded, without calling an
outside service. The engine is a Rust library with an experimental C interface.
It is pre-release software and has not had a security audit.

```rust
use openari_core::{Decision, Verifier};

let verifier = Verifier::default().with_evaluation_time(now_unix_seconds);
let report = verifier.verify(&uploaded_bytes)?;
if report.decision == Decision::Verified {
    // Apple signed the embedded reference JPEG. Revocation was not checked.
}
```

## Handling uploads safely

1. **Limit the request first.** Enforce size, rate, and concurrency limits
   before buffering the file.
2. **Verify fixed bytes.** Store the upload, verify exactly those bytes in a
   bounded worker queue, and keep the report with the file's hash.
3. **Accept only `verified`.** Decide whether to reject or hold
   `indeterminate` photos. Most photos have no Reference Image, so this result
   is normal.
4. **Show the right image.** The result applies to the embedded reference
   image. Do not label the outer photo, a thumbnail, or a re-encoded copy as
   verified.
5. **Keep your other checks.** Malware scanning and safe image decoding are
   separate jobs.

The [upload integration plan](https://github.com/open-ari/open-ari-core/blob/main/docs/upload-integration.md)
has more detail.
