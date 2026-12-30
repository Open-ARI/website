# Roadmap

Last updated: 2026-12-30.

## Done

- Offline verification of JPEG exports in format 1.3, checked on a real
  iPhone 18 Pro photo
- HEIC support, tested on synthetic files
- Detection of photos whose Reference Image was removed
- Published test files, compared with PPS Lab's independent verifier on every
  change

## Next

- Confirm HEIC support on a real Apple file
- Collect real sample photos that can be shared publicly
- Get an independent security review

## Later

- Revocation checks, once Apple's data is available in a usable form
- A stable C interface, then packages for Python and Go, followed by .NET and Java
- Tested examples for upload services
- Packaged releases

Dates depend on evidence and review. The
[detailed milestones](https://github.com/open-ari/open-ari-core/blob/main/docs/roadmap.md)
are in the core repository. [Camera capture research](capture.md) is a separate
project with its own plan.
