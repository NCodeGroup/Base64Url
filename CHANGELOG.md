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

### Fixed

- The CI workflow's build job packs the library again, so publishing a GitHub release uploads the package and its symbol package to the release and pushes them to nuget.org ([#41](https://github.com/NCodeGroup/Base64Url/issues/41)).

[Unreleased]: https://github.com/NCodeGroup/Base64Url/compare/v2.0.1...HEAD
