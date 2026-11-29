# Migrating from NCode.Base64Url

NCode.Base64Url is retired ([ADR-1000](decisions/1000-ncode-base64url-is-retired-in-favor-of-the-bcls-base64url.md)).
Every published version stays on nuget.org, deprecated, and works as it does, but no version gets fixes. Its
replacement, `System.Buffers.Text.Base64Url`, is maintained by the .NET team and is faster at every size measured
([#43](https://github.com/NCodeGroup/Base64Url/issues/43)).

## Choose a Replacement

| Your code | Use |
| --- | --- |
| Targets the current LTS | `System.Buffers.Text.Base64Url`, built in. For `ReadOnlySequence<T>` input or `IBufferWriter<T>` output, NCode.Buffers 5.6.0 or later, the first version with `BinaryTextEncoding.WriteEncoded` and `WriteDecoded`. |
| Targets an older .NET, .NET Standard 2.0 or .NET Framework 4.6.2 or later | `System.Buffers.Text.Base64Url` from the `Microsoft.Bcl.Memory` package. NCode.Buffers targets the current LTS only, so for sequences and buffer writers copy the [fallback helper](#fallback-helper). |
| Decodes tokens, signatures, cache keys or other text that acts as an identity | NCode.Buffers' `BinaryTextFormat.Base64UrlStrict`, or the BCL's `Base64Url.IsValid` with a check for `=` and whitespace, as [Canonical Text](#canonical-text) shows. |

> [!IMPORTANT]
> Reference `Microsoft.Bcl.Memory` at a version that
> [GHSA-73j8-2gch-69rq](https://github.com/advisories/GHSA-73j8-2gch-69rq) (CVE-2026-26127, a denial of service in
> .NET) lists as patched, or later, and keep the .NET runtime patched.

### Steps

1. Remove the `NCode.Base64Url` package reference, and add `Microsoft.Bcl.Memory` or `NCode.Buffers` where the table
   says.
2. Replace `using NCode.Encoders;` with `using System.Buffers.Text;`, and add `using NCode.Buffers;` where code calls
   `BinaryTextEncoding`, `BinaryTextFormat` or `GetSpanLease`. Both libraries call their class `Base64Url`, so the
   compiler flags each call to change.
3. Change each call as [API Mapping](#api-mapping) says.
4. Check the [behavior differences](#behavior-differences) against the text your code decodes.
