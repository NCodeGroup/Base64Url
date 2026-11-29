# Architecture

How NCode.Base64Url is built. [assurance-case.md](assurance-case.md) explains why the design meets its security
requirements.

## Components

NCode.Base64Url is one package, `NCode.Base64Url`, whose whole public API is one static class. It has no state, no
I/O and no run-time dependencies.

| Component | Role |
| --- | --- |
| `NCode.Encoders.Base64Url` (`NCode.Base64Url/Base64Url.cs`) | The public API: the count methods, `Encode`/`TryEncode` and `Decode`/`TryDecode` over spans, `ReadOnlySequence<T>` and `IBufferWriter<T>`. |
| The encoding and decoding maps | The 64-character base64url alphabet, and the 256-entry table that maps a character back to its 6-bit value, or to -1 for a character outside the alphabet. |
| The block codecs | Encode 3 bytes to 4 characters and decode 4 characters to 3 bytes, with the partial last block's padding omitted. |
| The sequence paths | Walk a `ReadOnlySequence<T>` segment by segment, carrying a block split across segments through a stack buffer. |
| `NCode.Base64Url.Tests` | xUnit tests that round-trip data through the public overloads, over spans, sequences and buffer writers. |

## Design Rules

- No state and no allocation beyond the result: `Encode` and `Decode` allocate only the string or array they return,
  and the `Try` and `IBufferWriter<T>` overloads write into the caller's memory.
- Decisions the design rests on are recorded in [decisions/](decisions/README.md).
- Warnings are errors ([ADR-0100](decisions/project-template/0100-warnings-are-errors-in-every-project.md)), and
  disallowed APIs are banned at build time
  ([ADR-0102](decisions/project-template/0102-disallowed-apis-are-banned-at-build-time.md)).
- The public API is tracked and evolves compatibly
  ([ADR-0131](decisions/project-template/0131-public-api-is-tracked-and-evolves-compatibly.md)), and each package is
  validated against the last published package
  ([ADR-0147](decisions/project-template/0147-packages-are-validated-against-the-last-published-package.md)).

## Build and Release

CI runs the project's commands on every pull request
(`.github/workflows/ci.yml`). Releases are tagged and published as
[ADR-0016](decisions/project-template/0016-releases-are-tagged-and-published-when-their-pull-request-merges.md)
records. `publish.yml` tests and packs the tagged commit, pushes to nuget.org through trusted publishing once a
maintainer approves the `nuget` environment, and calls `release-provenance.yml` and `raise-baseline.yml`
([ADR-0137](decisions/project-template/0137-the-release-workflow-starts-package-publishing.md),
[ADR-0151](decisions/project-template/0151-release-follow-ups-are-jobs-publish-calls.md)).
