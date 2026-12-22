# openari CLI

Build from [open-ari-core](https://github.com/open-ari/open-ari-core). No production
release or package is available yet.

The executable is named `openari`; its Rust package is `openari-cli`.

```sh
cargo run -p openari-cli -- capabilities
cargo run -p openari-cli -- inspect photo.jpg
cargo run -p openari-cli -- structure photo.jpg
cargo run -p openari-cli -- verify photo.jpg
cargo run -p openari-cli -- reference photo.jpg reference.jpg
```

Commands output JSON. `inspect` reports a prefix hint only. `structure` lists
JPEG segments, TIFF/DNG directories, or ISOBMFF/HEIC boxes and items with byte
offsets, lengths, and SHA-256 digests, plus findings such as truncation or
trailing data. It helps locate unknown payloads; it does not identify ARI data.
Its output can include camera make, model, and other metadata, so treat it as
sensitive. `verify` checks an Apple Reference Image offline and exits 0 when verified, 1
when rejected, and 3 when indeterminate (for example, no Reference Image, a
stripped one, or an unsupported version). JPEG exports and HEIC files are
supported. `--strict` requires a revocation check and so
never verifies today. `--trust-anchor root.der` replaces the built-in Apple
root. `reference` writes the embedded reference JPEG, the image the signature
actually covers, without verifying it. Exit 2 covers usage, input, and
execution errors.
The CLI limits input to 64 MiB and does not upload files.
