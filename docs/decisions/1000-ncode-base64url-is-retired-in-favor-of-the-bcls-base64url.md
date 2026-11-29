# 1000. NCode.Base64Url is retired in favor of the BCL's Base64Url

- **Status:** Accepted
- **Date:** 2026-11-29
- **Deciders:** @polewskm, the maintainer

## Context

NCode.Base64Url (`NCode.Encoders.Base64Url`, latest release 2.0.1) predates the BCL's `System.Buffers.Text.Base64Url`.
The BCL's class is built into the current LTS, and the `Microsoft.Bcl.Memory` package provides it on an older .NET,
.NET Standard 2.0 and .NET Framework 4.6.2 or later. It does everything NCode.Base64Url does except the
`ReadOnlySequence<T>` input and `IBufferWriter<T>` output overloads, which NCode.Buffers 5.6.0 adds as
`BinaryTextEncoding.WriteEncoded` and `WriteDecoded`
([NCodeGroup/Buffers#140](https://github.com/NCodeGroup/Buffers/issues/140)).

The BCL's class is vectorized. In measurements on 2026-11-29 with BenchmarkDotNet on the current LTS's runtime, it
takes between 3% and 72% of NCode.Base64Url's time for inputs of 32 bytes to 64 KB, and it allocates the same
([#43](https://github.com/NCodeGroup/Base64Url/issues/43) has the figures). The .NET team maintains it;
NCode.Base64Url has one maintainer.

The two decoders differ on unusual input. NCode.Base64Url rejects `=` padding and whitespace but accepts text whose
unused low bits aren't zero, such as `SGVsbG9` for the bytes of `SGVsbG8`, so several spellings decode to the same
bytes. The BCL accepts padding and whitespace and rejects such text.

Neither publishing path works: `main.yml`'s publish job needs a `NUGET_APIKEY` secret that doesn't exist, and
`publish.yml` needs the `nuget` environment and the `NUGET_USER` variable
([#27](https://github.com/NCodeGroup/Base64Url/issues/27)).

## Decision

NCode.Base64Url is retired. It gets no further development and no further package release, and it gets no
`[Obsolete]` attribute; the code on `main` stays what shipped as 2.0.1. Every version on nuget.org is deprecated
(reason Legacy, alternate package `Microsoft.Bcl.Memory`) with a message that links
[docs/migration.md](../migration.md), and the repository is archived.

The replacements:

- `System.Buffers.Text.Base64Url`.
- For sequences and buffer writers, NCode.Buffers' `BinaryTextEncoding.WriteEncoded` and `WriteDecoded`, or the guide's
  fallback helper on targets NCode.Buffers doesn't support (it targets the current LTS only).
- For tokens, signatures and other identities, NCode.Buffers' `BinaryTextFormat.Base64UrlStrict`, or the BCL's
  `Base64Url.IsValid` with a check for `=` and whitespace.

## Options considered

- Keep maintaining the library (rejected): it duplicates a faster BCL class that the .NET team maintains.
- Turn 2.x into a wrapper over the BCL (rejected): the BCL rejects the non-canonical text 2.0.1 accepts, a behavior
  change consumers can observe, which needs a major version, and a wrapper adds nothing over calling the BCL directly.
- A documentation-only release (rejected): neither publishing path works, and it reaches only people who upgrade, while
  nuget.org's deprecation banner reaches every user through Visual Studio's package manager and
  `dotnet list package --deprecated`.
- An `[Obsolete]` attribute (rejected): it needs a release, and its warning breaks builds that treat warnings as
  errors.
- Retire, deprecate on nuget.org and archive (chosen): it needs no release and changes no consumer's build or behavior,
  and the deprecation reaches every user.

## Consequences

- No consumer's build or behavior changes, and every published version stays downloadable and works as it does.
- No version gets fixes, including the XML documentation's claim that the decoder accepts padding
  ([#39](https://github.com/NCodeGroup/Base64Url/issues/39)), which the READMEs correct.
- A caller that moves to the BCL gets padding and whitespace accepted and non-zero unused bits rejected. A caller whose
  encoded text acts as an identity uses `Base64UrlStrict` or the canonical check in the guide.
- Archiving stops CI, Dependabot and the template-update workflow and makes the repository read-only.
- Smell: a request to fix or extend NCode.Base64Url, which the migration guide answers.

## References

- [#43](https://github.com/NCodeGroup/Base64Url/issues/43)
- [docs/migration.md](../migration.md)
- [NCodeGroup/Buffers#140](https://github.com/NCodeGroup/Buffers/issues/140)
- [NCode.Buffers ADR-1031](https://github.com/NCodeGroup/Buffers/blob/main/docs/decisions/1031-a-strict-base64url-format-decodes-only-the-canonical-unpadded-text-jose-requires.md)
- [`System.Buffers.Text.Base64Url`](https://learn.microsoft.com/dotnet/api/system.buffers.text.base64url)
- [Microsoft.Bcl.Memory](https://www.nuget.org/packages/Microsoft.Bcl.Memory)
- [#39](https://github.com/NCodeGroup/Base64Url/issues/39)
- [#27](https://github.com/NCodeGroup/Base64Url/issues/27)
