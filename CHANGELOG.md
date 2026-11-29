# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `PublicAPI.Shipped.txt` records the public API released as v2.0.1, which the public API analyzers now track. `PublicAPI.Unshipped.txt` is empty until the next change.

### Changed

- Updated the project to project-template v0.61.2.
- Sealed the `MemorySegment<T>` test helper and enabled XML documentation in the test project, as the template's analyzers require.
- Updated the project to project-template v0.145.1, which records the contribution policy, curated: issues and discussion are welcome, and code is by invitation while the design settles ([#29](https://github.com/NCodeGroup/Base64Url/issues/29)).
- Package versions come from `version.json` through Nerdbank.GitVersioning, which keeps the 2.x assemblies' AssemblyVersion at 2.0.1.0, the published 2.0.1's, until the next major version sets it back to the major's, and each pack is validated against the published 2.0.1 package ([#29](https://github.com/NCodeGroup/Base64Url/issues/29)).
- The package has its own readme, and its description and tags reach nuget.org again ([#29](https://github.com/NCodeGroup/Base64Url/issues/29)).

### Deprecated

- NCode.Base64Url is deprecated in favor of `System.Buffers.Text.Base64Url`, built into the current LTS and provided by `Microsoft.Bcl.Memory` on older frameworks, with NCode.Buffers' `BinaryTextEncoding` for `ReadOnlySequence<T>` and `IBufferWriter<T>`. [docs/migration.md](docs/migration.md) maps every method. No further release is planned, and the repository is to be archived ([#43](https://github.com/NCodeGroup/Base64Url/issues/43), [ADR-1000](docs/decisions/1000-ncode-base64url-is-retired-in-favor-of-the-bcls-base64url.md)).

### Fixed

- The CI workflow's build job packs the library again, so publishing a GitHub release uploads the package and its symbol package to the release and pushes them to nuget.org ([#41](https://github.com/NCodeGroup/Base64Url/issues/41)).
- The READMEs say the decoder rejects `=` padding and whitespace, as it does, instead of claiming it accepts padded input ([#39](https://github.com/NCodeGroup/Base64Url/issues/39), [#43](https://github.com/NCodeGroup/Base64Url/issues/43)).

## [2.0.1] - 2026-01-17

### Changed

- The XML documentation and the README describe every method, with examples.

## [2.0.0] - 2026-01-11

### Added

- `Encode(ReadOnlySequence<byte>)` returns a sequence's base64url text as a string.

### Changed

- The package targets `net8.0` and `net10.0`.

### Removed

- The `net6.0` and `netstandard2.1` targets.

## [1.1.2] - 2023-07-30

### Changed

- The sequence overloads encode and decode a single-segment sequence through its span.

## [1.1.1] - 2023-07-28

### Added

- `TryEncode(ReadOnlySequence<byte>, Span<char>, out int)` and `TryDecode(ReadOnlySequence<char>, Span<byte>, out int)`, which write a sequence into a span without a buffer writer.

## [1.1.0] - 2023-07-28

### Added

- `Encode(ReadOnlySequence<byte>, IBufferWriter<char>)` and `Decode(ReadOnlySequence<char>, IBufferWriter<byte>)`, which take their input as a `ReadOnlySequence<T>`.

## [1.0.0] - 2023-07-15

### Changed

- The first stable release, with the public API of 0.0.4.

## [0.0.4] - 2023-07-15

### Changed

- Build and packaging changes only; the public API is unchanged.

## [0.0.3] - 2023-07-15

### Changed

- Build and packaging changes only; the public API is unchanged.

## [0.0.2] - 2023-07-15

### Changed

- The first version published to nuget.org, with the public API of 0.0.1.

## [0.0.1] - 2023-07-15

### Added

- `NCode.Encoders.Base64Url`, which encodes binary data as base64url text and decodes it: `Encode`, `TryEncode`, `Decode` and `TryDecode` over spans, strings and `IBufferWriter<T>`, with `GetCharCountForEncode` and `GetByteCountForDecode`, for `net6.0` and `netstandard2.1`. This version was tagged but not published to nuget.org.

[Unreleased]: https://github.com/NCodeGroup/Base64Url/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/NCodeGroup/Base64Url/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/NCodeGroup/Base64Url/compare/v1.1.2...v2.0.0
[1.1.2]: https://github.com/NCodeGroup/Base64Url/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/NCodeGroup/Base64Url/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/NCodeGroup/Base64Url/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/NCodeGroup/Base64Url/compare/v0.0.4...v1.0.0
[0.0.4]: https://github.com/NCodeGroup/Base64Url/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/NCodeGroup/Base64Url/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/NCodeGroup/Base64Url/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/NCodeGroup/Base64Url/releases/tag/v0.0.1
