# Security Policy

## Report a Vulnerability

Report a vulnerability in NCode.Base64Url privately. Never put it in a public issue, pull request or discussion: that tells attackers about it before a fix exists.

On the repository's **Security** tab, choose **Report a vulnerability**. The report reaches the maintainers only, and the fix is discussed in a private security advisory until it is released. If the tab has no such button, open an issue that asks for a private contact, and leave out every detail of the vulnerability.

[//]: # "Maintainers: the button appears once private vulnerability reporting is turned on in the repository's security settings."

Include:

- what is affected: the package and its version, and the file, endpoint or feature;
- how to reproduce it, as steps or a proof of concept;
- what it lets an attacker do;
- any fix or mitigation you know of, and how you'd like to be credited.

## What to Expect

- An acknowledgement of the report within 14 days, then whether it is confirmed.
- No fix: no version gets fixes, as Supported Versions says. A confirmed vulnerability is described in a security advisory, with how to avoid it, usually by migrating.
- Disclosure coordinated with you: the security advisory is published once it says how to avoid the vulnerability. Keep the details private until then.
- Credit for the report in the advisory, unless you'd rather not be named.

## Supported Versions

No version gets fixes: NCode.Base64Url is retired ([ADR-1000](docs/decisions/1000-ncode-base64url-is-retired-in-favor-of-the-bcls-base64url.md)), and no further release is planned. Migrate to `System.Buffers.Text.Base64Url`, as [docs/migration.md](docs/migration.md) says.

| Version | Fixes |
| --- | --- |
| Every version | No |

## Verify a Package

Once the one-time setup in `.github/workflows/publish.yml` is done (the `nuget` environment, the trusted publishing policy and `NUGET_USER`), the packages are built in CI from a tagged commit of this repository, deterministically and with Source Link. They reach nuget.org only through `.github/workflows/publish.yml`, which publishes them from a published GitHub release through nuget.org trusted publishing: no long-lived API key exists, and each package's version is its release's tag.

- Each package's PDB maps every source file to its commit in this repository, and its symbol package (`.snupkg`) is on the nuget.org symbol server. With Source Link and the nuget.org symbol server turned on in your debugger, you step into the exact source a package was built from. NuGet Package Explorer shows whether a package's Source Link and deterministic build are valid.
- nuget.org signs every package it accepts: `dotnet nuget verify --all <package>.nupkg` checks that signature.

## Scope

In scope: the code, build and CI configuration in this repository and the packages built from it, including a vulnerability that comes from how NCode.Base64Url uses a dependency.

Out of scope: a vulnerability in a dependency itself. Report it to that project. Once it publishes a fix, an issue or pull request here that moves to the fixed version is welcome, though Dependabot usually proposes it first.
