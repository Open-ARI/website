<script setup>
import { withBase } from 'vitepress'
</script>

# OpenARI

<img class="openari-logo" :src="withBase('/brand/openari-logo-web.png')" alt="OpenARI mosaic logo: overlapping photo and filmstrip with a checkmark" width="582" height="496" fetchpriority="high">

Independent open-source tools for Apple Reference Image.

OpenARI is building a common verification engine for image upload services,
forensic tools, and language libraries. Applications should be able to verify
supported evidence locally, with explicit trust policy and resource limits.

**Current status:** offline verification of Apple Reference Image JPEG exports
works for format version 1.3, based on a reverse-engineered profile that two
independent verifiers agree on. Revocation is not checked, and the signature
covers the embedded reference image rather than the photo you see. No security
audit has occurred. See [what a verified result means](status.md).

Start with [compatibility and status](status.md), the [CLI](cli.md), or the
[implementation roadmap](roadmap.md).

OpenARI is maintained by Shaun Murphy. [Support development](https://github.com/sponsors/shoon).
