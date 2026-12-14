# LiteRMM client fork

Fork of [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) used to ship the
LiteRMM remote-support client. See ADR 0002 in the LiteRMM repository for the
reasoning: RustDesk derives its configuration directory and service name from the
application name, so coexisting with a RustDesk already installed on a machine
requires a build that carries a different name.

## Modifications

1. **Build-time rebrand** — step `Rebrand as LiteRMM` in
   `.github/workflows/flutter-build.yml`. The Windows build rewrites the
   application name in the `hbb_common` submodule from `RustDesk` to `LiteRMM`,
   then fails if the substitution did not apply.

   The value lives in a submodule rather than in this repository, so the change is
   applied at build time instead of being committed here. The `grep` guard makes a
   future upstream move of that line fail the build loudly, instead of silently
   shipping a client still named RustDesk.

2. Branding assets: not replaced yet.

## Licence

AGPL-3.0, as upstream. This fork keeps `LICENCE` and publishes its changes. The
RustDesk name and logo are not used.

## Building

The upstream workflows are kept as-is. A Windows build runs through
**"Flutter Tag Build"** (manual dispatch), which calls `flutter-build.yml`. The
signing steps are skipped automatically when `SIGN_BASE_URL` is absent, and the
unsigned artifact is uploaded as `rustdesk-unsigned-windows-x86_64`.
