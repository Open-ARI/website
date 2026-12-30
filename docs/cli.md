# Get started

`openari` is a command-line tool that checks Apple Reference Images. It works
offline and never uploads files. There is no packaged release yet, so you build
it from source.

## Build it

You need Git and [Rust](https://rustup.rs) 1.88 or later.

```sh
git clone https://github.com/open-ari/open-ari-core
cd open-ari-core
cargo build --release -p openari-cli
```

The program is `target/release/openari`. The examples below assume it is on
your `PATH`.

## Verify a photo

```sh
openari verify photo.jpg
```

This accepts JPEG exports and HEIC files up to 64 MiB. It prints a JSON report
and sets the exit status:

| Exit status | Decision | Meaning |
| --- | --- | --- |
| 0 | `verified` | Every required check passed. |
| 1 | `rejected` | Reference Image data is present, but a check failed. |
| 3 | `indeterminate` | No Reference Image, a stripped one, or an unsupported version. |
| 2 | none | Usage, input, or execution error. |

Use the original file. Many apps re-encode photos when sharing, which removes
the signed data. Read [what a verified result means](status.md#what-a-verified-result-means)
before relying on one.

## Look at what was signed

The signature covers a reference JPEG embedded in the file, not the photo you
normally see. Extract it and compare the two:

```sh
openari reference photo.jpg reference.jpg
```

This writes the embedded image without verifying it.

## Try it without an iPhone photo

The repository includes [test files](https://github.com/open-ari/open-ari-core/tree/main/tests/vectors/reference-image)
signed with a test key. Tell the verifier to trust the test root:

```sh
cd tests/vectors/reference-image
openari verify valid.jpg --trust-anchor test-root.der
openari verify tampered-reference.jpg --trust-anchor test-root.der
openari verify stripped.jpg --trust-anchor test-root.der
```

These give `verified`, `rejected`, and `indeterminate`.

## Options for verify

| Option | Effect |
| --- | --- |
| `--trust-anchor root.der` | Replaces the built-in Apple root. Can be repeated. |
| `--strict` | Requires a revocation check. Never verifies today, because that data is not available offline. |

## Other commands

| Command | Output |
| --- | --- |
| `openari capabilities` | Supported format versions, containers, and policies. |
| `openari inspect FILE` | The container type and the Reference Image version, if present. |
| `openari structure FILE` | JPEG segments, TIFF/DNG directories, or HEIC boxes, with offsets and hashes. |

`structure` output can include the camera model and other metadata, so treat it
as sensitive.
