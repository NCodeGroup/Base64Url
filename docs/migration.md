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

## API Mapping

In this table, `Base64Url` is `System.Buffers.Text.Base64Url`, and `BinaryTextEncoding` and `BinaryTextFormat` are
NCode.Buffers'.

| NCode.Base64Url | Replacement |
| --- | --- |
| `Encode(ReadOnlySpan<byte>)` | `Base64Url.EncodeToString(bytes)` |
| `Encode(ReadOnlySequence<byte>)` | `using var lease = sequence.GetSpanLease(isSensitive);` then `Base64Url.EncodeToString(lease.Span)` |
| `Encode(ReadOnlySpan<byte>, IBufferWriter<char>)` | `BinaryTextEncoding.WriteEncoded(bytes, BinaryTextFormat.Base64Url, writer)` |
| `Encode(ReadOnlySequence<byte>, IBufferWriter<char>)` | `BinaryTextEncoding.WriteEncoded(sequence, BinaryTextFormat.Base64Url, isSensitive, writer)` |
| `TryEncode(ReadOnlySpan<byte>, Span<char>, out int)` | `Base64Url.TryEncodeToChars(bytes, chars, out written)` |
| `TryEncode(ReadOnlySequence<byte>, Span<char>, out int)` | a lease, as above, then `Base64Url.TryEncodeToChars` |
| `GetCharCountForEncode(int)` | `Base64Url.GetEncodedLength(int)`, which gives the same values |
| `Decode(ReadOnlySpan<char>)` | `Base64Url.DecodeFromChars(text)`, or `BinaryTextEncoding.RentDecoded(text, BinaryTextFormat.Base64UrlStrict, isSensitive, out bytes)` for secrets |
| `Decode(ReadOnlySpan<char>, IBufferWriter<byte>)` | `BinaryTextEncoding.WriteDecoded(text, BinaryTextFormat.Base64UrlStrict, writer)` |
| `Decode(ReadOnlySequence<char>, IBufferWriter<byte>)` | `BinaryTextEncoding.WriteDecoded(sequence, BinaryTextFormat.Base64UrlStrict, isSensitive, writer)` |
| `TryDecode(ReadOnlySpan<char>, Span<byte>, out int)` | `Base64Url.TryDecodeFromChars(text, bytes, out written)` |
| `TryDecode(ReadOnlySequence<char>, Span<byte>, out int)` | a lease, as above, then `Base64Url.TryDecodeFromChars` |
| `GetByteCountForDecode(int)` | `Base64Url.GetMaxDecodedLength(int)` |

- `GetMaxDecodedLength` returns an upper bound, and doesn't throw for a length that leaves one character over, as
  `GetByteCountForDecode` does: use the written count each decode method reports.
- Both libraries return `false` from `Try…` when the destination is too small, and throw `FormatException` on invalid
  text.
- `GetSpanLease` (NCode.Buffers' `SequenceExtensions`) returns a `RefSpanLease<T>` to dispose: a single-segment
  sequence is used in place, and a longer one is copied into a rented buffer.
- `RentDecoded` returns an `IMemoryOwner<byte>` to dispose, such as
  `using var owner = BinaryTextEncoding.RentDecoded(...)`.
- `isSensitive: true` clears each buffer NCode.Buffers rents when it is returned; pass it for keys, tokens and other
  secrets.
- Decoding uses `BinaryTextFormat.Base64UrlStrict` because, like NCode.Base64Url, it rejects `=` padding and whitespace;
  `BinaryTextFormat.Base64Url` accepts both, as the BCL does.

## Behavior Differences

Both encoders write identical text for every input length from 0 to 2,048 bytes, and each decoder decodes the other's
output; they differ only on unusual input.

| Input | NCode.Base64Url | BCL `Base64Url` | NCode.Buffers `Base64UrlStrict` |
| --- | --- | --- | --- |
| `SGVsbG8=` (padded) | throws | accepts | throws |
| Whitespace or line breaks | throws | skips them | throws |
| `SGVsbG9` (unused low bits not zero) | **accepts**, as the same bytes as `SGVsbG8` | throws | throws |
| A length that leaves one character over, a character outside the alphabet, or `+` or `/` | throws | throws | throws |

- Padded text and whitespace, which NCode.Base64Url rejects with `FormatException` (despite its XML documentation,
  [#39](https://github.com/NCodeGroup/Base64Url/issues/39)), decode with the BCL; code that must keep rejecting them
  uses `Base64UrlStrict` or the canonical check below.
- Text with non-zero unused bits, which NCode.Base64Url decodes as the same bytes as the canonical text, throws
  `FormatException` with the BCL and `Base64UrlStrict`; text NCode.Base64Url encoded never has them, so only text from
  elsewhere is affected. That matters wherever the encoded text acts as an identity, such as a cache key, a comparison
  or a signature, where JOSE ([RFC 7515 section 2](https://www.rfc-editor.org/rfc/rfc7515#section-2)) requires exactly
  one spelling.
- The last row throws `FormatException` everywhere, as before.

### Canonical Text

The BCL's `Base64Url.IsValid` accepts `=` padding and the whitespace the BCL skips (space, tab, CR and LF) and rejects
everything else the strict format rejects, so this check accepts only canonical unpadded text, on every framework the
BCL class supports:

```csharp
static bool IsCanonicalBase64Url(ReadOnlySpan<char> text) =>
    text.IndexOfAny("= \t\r\n".AsSpan()) < 0 && Base64Url.IsValid(text);
```

## Fallback Helper

For targets NCode.Buffers doesn't support, this class gives the sequence and buffer-writer overloads with only the BCL,
or `Microsoft.Bcl.Memory` where the BCL class isn't built in. Its decoder is the BCL's, so it accepts padding and
whitespace: check text that acts as an identity with `IsCanonicalBase64Url` first.

- It was checked on 2026-11-29 against NCode.Base64Url 2.0.1: the round trip matches for every length from 0 to 2,048
  bytes, with segment sizes of 1, 3, 5, 7 and 1,024.
- Whitespace that straddles a segment boundary decodes.
- Invalid text throws `FormatException`.
- It compiles for .NET Standard 2.0, .NET Framework 4.6.2 and the current LTS.

```csharp
using System;
using System.Buffers;
using System.Buffers.Text;

public static class Base64UrlBuffers
{
    public static int Encode(ReadOnlySpan<byte> bytes, IBufferWriter<char> writer)
    {
        var destination = writer.GetSpan(Base64Url.GetEncodedLength(bytes.Length));
        var written = Base64Url.EncodeToChars(bytes, destination);
        writer.Advance(written);
        return written;
    }

    public static int Encode(ReadOnlySequence<byte> sequence, IBufferWriter<char> writer)
    {
        if (sequence.IsSingleSegment)
            return Encode(sequence.First.Span, writer);

        var length = checked((int)sequence.Length);
        var rented = ArrayPool<byte>.Shared.Rent(length);
        try
        {
            sequence.CopyTo(rented);
            return Encode(rented.AsSpan(0, length), writer);
        }
        finally
        {
            ArrayPool<byte>.Shared.Return(rented, clearArray: true);
        }
    }

    public static int Decode(ReadOnlySpan<char> chars, IBufferWriter<byte> writer)
    {
        var destination = writer.GetSpan(Base64Url.GetMaxDecodedLength(chars.Length));
        var written = Base64Url.DecodeFromChars(chars, destination);
        writer.Advance(written);
        return written;
    }

    public static int Decode(ReadOnlySequence<char> sequence, IBufferWriter<byte> writer)
    {
        if (sequence.IsSingleSegment)
            return Decode(sequence.First.Span, writer);

        var length = checked((int)sequence.Length);
        var rented = ArrayPool<char>.Shared.Rent(length);
        try
        {
            sequence.CopyTo(rented);
            return Decode(rented.AsSpan(0, length), writer);
        }
        finally
        {
            ArrayPool<char>.Shared.Return(rented, clearArray: true);
        }
    }
}
```
