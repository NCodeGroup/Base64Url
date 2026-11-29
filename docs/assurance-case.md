# Assurance Case

This page states NCode.Base64Url's security requirements, the threats it considers, and why the design and the way it
is built meet them. [architecture.md](architecture.md) describes the components; [README.md](../README.md) is the
user-facing summary.

## Security Requirements

- **R1.** Decoding accepts only the base64url alphabet, `A`-`Z`, `a`-`z`, `0`-`9`, `-` and `_`, and throws a
  `FormatException` for any other character, the standard Base64 `+` and `/` included.
- **R2.** Decoding throws a `FormatException` for a length that no encoding produces, one that leaves a remainder of 1
  when divided by 4.
- **R3.** Encoding writes only the base64url alphabet, without padding.
- **R4.** The library holds no state, does no I/O, and has no run-time dependencies.

Users must not rely on it for anything else: the decoder checks the alphabet and the length, not what the data means,
and the lookup tables are indexed by the data, so the time encoding or decoding takes isn't constant.

## Threat Model

The library runs in its caller's process, with its caller's rights. The trust boundary is its public API: the text
it decodes is untrusted, and the memory the caller passes it is the caller's.

| Threat | In scope | Countered by |
| --- | --- | --- |
| Text that isn't base64url reaches the decoder | Yes | R1 and R2 |
| A tampered package reaches a consumer | Yes | Release integrity, under Evidence |
| A timing side channel reveals encoded or decoded data | No | Users must not rely on constant time, above |

## Secure Design Principles Applied

- **Economy of mechanism:** one static class, two lookup tables and no state.
- **Fail-safe defaults:** an invalid character or length throws; nothing is skipped or guessed.
- **Complete mediation:** every decoding path maps every character through the decoding table, which rejects each
  character outside the alphabet.
- **Least privilege:** no I/O, reflection, global state or run-time dependency.
- **Open design:** the alphabet is RFC 4648's, and the source is public.

## Common Weaknesses Countered

- CWE-20, Improper Input Validation: R1 and R2.
## Evidence

- **Tests:** `NCode.Base64Url.Tests` round-trips data through the public overloads, over spans, sequences and buffer
  writers, and `./build/dod.ps1` runs them.
- **Gate:** `./build/dod.ps1` builds in Release with warnings as errors
  ([ADR-0100](decisions/project-template/0100-warnings-are-errors-in-every-project.md)), runs the analyzers and the
  banned-API list in `build/BannedSymbols.txt`
  ([ADR-0102](decisions/project-template/0102-disallowed-apis-are-banned-at-build-time.md)), and runs the tests; CI runs
  the commands on every pull request.
- **Static analysis:** with `.github/workflows/codeql.yml`, which runs CodeQL on every pull request, a fork's too, or
  else CodeQL's default setup configured and analyzing at least one language, the repository ruleset blocks a pull
  request that adds a CodeQL alert at warning level or above, or a security alert of any severity
  ([ADR-0005](decisions/project-template/0005-the-default-branch-accepts-changes-only-through-pull-requests.md),
  [ADR-0030](decisions/project-template/0030-the-code-scanning-rule-is-added-only-where-codeql-analyzes-a-language.md),
  [ADR-0044](decisions/project-template/0044-a-fork-pull-request-merges-without-a-bypass.md)).
- **Review:** every change reaches the default branch through a pull request with passing CI and every conversation
  resolved, and the ruleset refuses force pushes and deletion
  ([ADR-0005](decisions/project-template/0005-the-default-branch-accepts-changes-only-through-pull-requests.md),
  [ADR-0014](decisions/project-template/0014-every-pull-request-discussion-is-remediated-and-replied-to-before-it-merges.md)).
  NCode Review reviews each pull request and approves a clean one.
- **Dependencies:** pinned, and moved by reviewed updates
  ([ADR-0008](decisions/project-template/0008-external-inputs-are-pinned-and-kept-current.md)) that wait three days for
  a new version ([ADR-0009](decisions/project-template/0009-new-dependency-versions-wait-a-cooldown.md)). Dependabot
  proposes the updates. Central package management keeps one version of each package
  ([ADR-0101](decisions/project-template/0101-central-package-management.md)).
- **Release integrity:** packages are deterministic and source-linked
  ([ADR-0130](decisions/project-template/0130-source-link-and-symbol-packages.md)). `publish.yml` builds them from a
  tagged commit the default branch holds and pushes them through nuget.org trusted publishing with no stored key, after
  a maintainer approves
  ([ADR-0135](decisions/project-template/0135-packages-are-published-from-a-github-release-through-trusted-publishing.md),
  [ADR-0137](decisions/project-template/0137-the-release-workflow-starts-package-publishing.md)), and each release
  carries signed provenance and an SBOM ([ADR-0139](decisions/project-template/0139-releases-carry-build-provenance.md),
  [ADR-0151](decisions/project-template/0151-release-follow-ups-are-jobs-publish-calls.md)).
  [SECURITY.md](../SECURITY.md#verify-a-package) says how to verify a package. Until issue #27 picks one publisher,
  `.github/workflows/main.yml` also pushes the packages, with a stored API key.
- **Response:** [SECURITY.md](../SECURITY.md) defines private reporting, coordinated disclosure and credit.

## Security Reviews

[//]: # "Maintainers: record each security review, newest first: its date, who did it, what it covered (the security requirements and the trust boundary above) and what it found. The OpenSSF Best Practices gold level asks for one in the last five years."

None recorded yet.
