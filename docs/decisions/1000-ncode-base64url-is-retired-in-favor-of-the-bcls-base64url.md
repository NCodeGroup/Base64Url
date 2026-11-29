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
