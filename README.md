<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo.svg" alt="DS Vault logo" width="120" height="120">
</picture>

# DS Vault by Defense Station

**One vault for every secret.**

[Overview](docs/DS-Vault-overview.md) · [Technical paper](docs/DS-Vault-technical.md) · [Open a sample vault](docs/tutorials/core-reader.md) · [Why we built it](PHILOSOPHY.md)

</div>

DS Vault is a format for encrypted vaults. You choose the software that opens your vault and the storage that keeps it. The goal is to let you switch either one without exporting your passwords, keys or files in plaintext.

This repository has the papers and guides. The [contracts](https://github.com/defensestation/ds-vault-contracts) hold the rules, tests and proofs, and the [skill](https://github.com/defensestation/ds-vault-skill) helps your AI agent build with them.

## Start here

| I want to… | Start with |
|---|---|
| Understand how it works | [Plain-language overview](docs/DS-Vault-overview.md) · [PDF](docs/DS-Vault-overview.pdf) |
| See a vault open | [Read a sample vault twice](docs/tutorials/core-reader.md) and see why one locker, a group of items, stays closed |
| Design a client or storage connector | [Technical paper](docs/DS-Vault-technical.md) · [PDF](docs/DS-Vault-technical.pdf) · [Project structure](docs/project-structure.md) |
| Build with an AI agent | [DS Vault skill](https://github.com/defensestation/ds-vault-skill) and its offline examples |
| Review the design | [Review guide](https://github.com/defensestation/ds-vault-contracts/blob/main/REVIEW.md) · [Report a security issue privately](SECURITY.md) |

## One vault, different kinds of access

Imagine a team shipping a new version of its software. The build job needs a signature. It sends the exact release message to a trusted vault host. If the permission requires a person’s approval, the host waits for that approval and records it as spent before signing. The job gets a signature. The key stays with the host.

The same format supports other ways to use a secret.

| Use case | What a client can do |
|---|---|
| Password manager | Match a website to a login, fill a password or use a passkey |
| Shared vault | Give members read or write access. Use separate vaults for different audiences |
| Secrets manager | Let a program retrieve a specific credential and support scheduled rotation |
| Key management | Sign a message or unwrap a data key under a permission |
| AI assistant | Request a permitted operation through a host, with one-use approval when required |

A program that receives a password can keep a copy. When a result is enough, give it permission to request that result.

## What you control

- **Storage.** A box store keeps encrypted data in sealed pieces called boxes. A register points to the latest history entry. Your client verifies the history and the boxes it opens. Storage can still observe traffic, withhold data or show an old version.
- **Software.** Build a client in your own language, with or without an AI agent. The [contracts](https://github.com/defensestation/ds-vault-contracts) define the format, protocols and conformance tests. Clients can support different [capabilities](docs/decisions/core-and-features.md).
- **Updates.** Official releases require a [publisher signature](https://github.com/defensestation/ds-vault-contracts/blob/main/RELEASES.md). You choose which version to trust and whether to require another reviewer. Changing to an incompatible format requires the owner’s explicit approval.
- **Recovery.** Keep backups of the encrypted vault and the recovery material separately. A kit can recover a key. It cannot recreate a missing file. [Recovery stops](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/recovery.md#complete-recovery) if a required box cannot be verified.

## What we’ve checked

The Go fixture generator and Node.js verifier cover **862 format checks**. The reference reader passed **320 core checks**. Lean checked **461 theorems** about the models under their stated assumptions. Both the generator and the verifier are ours.

The [interoperability suite](https://github.com/defensestation/ds-vault-contracts/blob/main/conformance/interop.md) has run with scripted responses and signed test data. We’re looking for independent clients that can open, edit and recover the same test vault. [Contributions are welcome](CONTRIBUTING.md).

The app holding the root key can read everything that key opens. Passing these checks cannot establish that an app is safe to use with real secrets.

## Licence

**Free for people. Free inside your company. Talk to us if you sell it.**

- **Personal and other noncommercial use** is free under the [PolyForm Noncommercial License](LICENSE.md).
- **Use inside your own company** is free under the [PolyForm Internal Use License](LICENSE-INTERNAL-USE.md).
- **Selling it, or hosting it for customers,** needs [written permission](COMMERCIAL.md). We intend to allow most requests.
- **Contributors** can [earn commercial permission](CONTRIBUTING.md#what-you-can-earn) through their work.

DS Vault is source-available under these terms. [Here's why.](PHILOSOPHY.md#is-this-open-source)
