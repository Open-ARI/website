---
layout: home
title: Verify Apple Reference Images offline
titleTemplate: OpenARI
hero:
  name: OpenARI
  text: Verify Apple Reference Images offline
  tagline: Open-source tools that check Apple's signature on a photo, on your own machine. Nothing is uploaded.
  image:
    src: /brand/openari-logo-web.webp
    alt: OpenARI logo, a mosaic of a photo, a filmstrip, and a checkmark
  actions:
    - theme: brand
      text: Get started
      link: /cli
    - theme: alt
      text: What a result means
      link: /status#what-a-verified-result-means
features:
  - title: Checks run locally
    details: The verifier makes no network requests. Photos never leave your machine or server.
  - title: Clear answers
    details: Each photo is verified, rejected, or indeterminate, with a reason and a JSON report of every check.
  - title: Detects stripped photos
    details: Tells you when a photo had a Reference Image that was removed, for example by a messaging app.
  - title: Built for untrusted files
    details: A Rust engine with strict size limits and fuzzed parsers. Unknown formats are never reported as verified.
---

## Check a photo

```sh
openari verify photo.jpg
```

| Result | Meaning |
| --- | --- |
| `verified` | Apple signed the reference image inside this file, and it has not been changed. |
| `rejected` | Reference Image data is present, but a check failed. |
| `indeterminate` | There is nothing to verify, or OpenARI does not support it. This is not evidence of forgery. |

There is no packaged download yet. [Build it from source](cli.md) with Rust.

## Know the limits

- **The signature covers an embedded reference image, not the photo you see.**
  Compare the two before relying on a result.
- **Revocation is not checked.** Apple's revocation data is not available offline.
- **HEIC support is unconfirmed.** It has been tested on synthetic files only.
  JPEG support has been checked on a real iPhone 18 Pro photo.
- **There has been no security audit.** Apple has not published the format, so
  support is based on reverse engineering.

See [compatibility and status](status.md) for details.

OpenARI is an independent project maintained by Shaun Murphy.
[Support development](https://github.com/sponsors/shoon).
