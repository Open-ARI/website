# How it works

Apple describes a capture and development process that produces signed reference
images. OpenARI's planned role is to inspect and verify the resulting evidence.
It cannot issue Apple capture attestations or reproduce Apple's private services.

## Apple's process

1. **Capture.** In Reference mode the camera sensor signs the pixels with a
   per-sensor ECDSA P-256 key certified at the factory. The Secure Enclave signs
   lens and exposure metadata. RFC 3161 timestamps give a lower and upper bound
   on capture time. Everything is stored as a DNG "secure digital negative".
2. **Development.** The phone uploads the negative to Private Cloud Compute,
   which checks the certificate chains, renders and compresses a JPEG, and
   hashes it. Apple's signing service signs that hash with a composite
   ML-DSA-87 and RSA-3072 signature, which is embedded in the JPEG.
3. **Packaging.** The phone embeds that signed reference JPEG inside the photo
   file, split across APP3 segments in a JPEG export or as a separate item in
   a HEIC. The photo you see is not itself signed. Apple also sets a flag in
   the photo's metadata; when the flag is present but the reference image is
   gone, OpenARI reports that it was stripped.
4. **Viewing.** Apple devices verify the signature and check revocation with
   Apple before showing the reference image.

The developed reference image carries Apple's signature, not a device or
photographer credential. An undeveloped negative carries device-specific
certificates and may include the serial number.

## OpenARI's role

OpenARI extracts the embedded reference JPEG, recomputes Apple's SHA-512 hash
tree over it, verifies the composite signature, and checks the certificate
chain to the Apple Prove root, all offline. It reports each check separately
and names the policy used. It cannot check revocation, and it rejects or
declines anything outside the supported format version rather than guessing.

A valid reference image does not authenticate an edited preview or establish
that a photographed scene is truthful. Applications must identify what was verified.

Read [Apple's announcement](https://security.apple.com/blog/apple-reference-image),
[PPS Lab's format write-up](https://pps-lab.com/blog/verifying-apple-reference-image/),
and the [OpenARI architecture](https://github.com/open-ari/open-ari-core/blob/main/docs/architecture.md).
