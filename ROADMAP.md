# Roadmap

NCode.Base64Url is retired
([ADR-1000](docs/decisions/1000-ncode-base64url-is-retired-in-favor-of-the-bcls-base64url.md)), and no further
development is planned. [docs/migration.md](docs/migration.md) says how to move to `System.Buffers.Text.Base64Url` and
NCode.Buffers.

## Scope

NCode.Base64Url covers what [README.md](README.md) describes, as the published 2.0.1 package ships it, and nothing is
added to it.

## Next Twelve Months

- No further development, release or fix is planned.

## Not Planned

- New features, fixes and releases, including a fix to the XML documentation's claim that the decoder accepts padding
  ([#39](https://github.com/NCodeGroup/Base64Url/issues/39)), since `System.Buffers.Text.Base64Url` replaces the
  library.
- A wrapper over `System.Buffers.Text.Base64Url`, which would change how the decoder treats non-canonical text and add
  nothing over calling it directly.
