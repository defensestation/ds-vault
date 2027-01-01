# DS Vault project structure

DS Vault has one format. Builders choose which operations their application offers. A client can verify that a passkey belongs to the right site without providing browser sign-in.

The [format index](https://github.com/defensestation/ds-vault-contracts/blob/main/format/README.md) defines compatibility. [Conformance](https://github.com/defensestation/ds-vault-contracts/blob/main/conformance/README.md) maps the rules to test drivers and related proofs. The skill packages a copy for offline use.

## Releases

The links here point to working repositories. Record the revision you tested.

Each official release requires the publisher’s signature. Builders decide whether to require a separate reviewer. Each published release fixes the specification, tests, Lean sources and installable AI skill together. A builder can [pin that set](https://github.com/defensestation/ds-vault-contracts/blob/main/RELEASES.md) and ship app updates independently. A corrected test gets a new release identifier and can still target format v1. Changing the vault incompatibly needs a new format and explicit owner approval under the [migration rules](https://github.com/defensestation/ds-vault-contracts/blob/main/format/core/releases.md). Version 1 has no converter.

## What belongs where

| Area | Responsibility | Example |
|---|---|---|
| Core | Anything two clients must agree on to read the same vault, verify its history and commit safely | Box encoding, keys, locker and item IDs, links, versions, security revisions, owner record, approval checks, register swaps |
| Feature specifications | The meaning of particular item contents and the rules for using them | Login fields, one-time codes, passkeys, cards, files, application secrets, signing and wrapping keys |
| Protocols | How separate programs or people exchange requests and results | A browser asking for a login, a service requesting a signature, a trustee releasing a share, a peer carrying encrypted boxes |
| Applications | The experience offered to a person or service | Password manager, secrets manager, KMS, CLI, browser extension, MCP server |
| Storage | How a client reads and writes encrypted data and advances the register | Folder, Git repository, object storage, peer, self-hosted server |

The dividing question is **could two clients disagree about whether this vault change is valid?** If so, the verification rule belongs in core. A client that never displays an administration screen still needs to verify a signed role change. Likewise, a basic reader needs to recognize the recovery threshold in the owner record. Running the trustee ceremony is a separate capability.

## Repository layout

```text
ds-vault/                       Product overview, architecture, decisions and tutorials
ds-vault-contracts/             Authoritative rules and public conformance tests
  format/
    README.md                   Entry point and compatibility table
    core/                       Encoding, cryptography, objects, history and storage interfaces
    features/                   Logins, codes, passkeys, cards, files, secrets and key operations
    protocols/                  Browser helpers, service requests, pairing, sharing and recovery
    backends/                   Folder, Git, object store, hosted and peer mappings
  conformance/                  Go fixtures, separate Node verifier and client test drivers
  proofs/                       Lean models with links to the rules and tests they cover
ds-vault-skill/                 One installable skill and task-specific build and review guides
  ds-vault/
    references/                 Guides selected by what the builder wants to make
    format/                     Checked copy of the format
    scripts/                    Checked copy of the test drivers
    conformance/                Fixture source and verifier for offline checks
    examples/                   Small working integrations using synthetic data
ds-vault-clients/               Proposed home for official implementations
  apps/                         Password manager, secrets manager, KMS and CLI
  integrations/                 Browser, MCP, identity, policy and provider adapters
  storage/                      Client-side adapters and self-hosted services
```

Folders organize the rules. They cannot isolate code that runs in the same process. We intend our own clients to follow the same contracts and tests available to independent builders. Each builder chooses the language, libraries and API. Disclose shared dependencies and allow independent update decisions. A third-party implementation can use the contracts, fixtures and tests without importing an official engine or contacting Defense Station.

## Three ways to build

| Builder | Uses | Can leave out |
|---|---|---|
| Password manager | Vault reader and writer, device unlock, logins, optional codes, passkeys and browser protocol | Service rotation, signing API, temporary provider logins |
| Secrets manager or KMS host | Vault reader and writer, protected key access, permission enforcement, selected service operations | Payment cards, browser autofill, login import |
| Storage provider | Box store, register or both, plus tests for the advertised operations | Root, item types, password handling, permission decisions |

A KMS caller can be even smaller. It asks a trusted host to sign with an allowed key and receives the result. It never opens the vault. A secrets manager may use the same service protocol while enabling a different set of operations. An identity provider can identify callers and a policy engine can restrict requests. Neither replaces the host's local authorization checks or the signatures required by the vault.

## Compatibility and safety

- **One format and one source of truth.** Publish a versioned contract bundle with its test data and checksums. Package that bundle in the skill so it also works offline. Keep tests runnable without an AI agent.
- **Optional implementation, precise behavior.** A builder chooses the features the application supports. Users need no feature switches. Publish the supported operations and the test results. A receiving client must decline an unsupported operation and say what it cannot do.
- **Preserve unfamiliar data.** Existing optional CBOR fields must survive edits. Unknown required fields and history actions still stop verification. For a recognized item whose contents an app cannot safely edit, preserve its original links and boxes. Stop any operation, including rotation, migration or cleanup, that would need missing validation or could discard data.
- **No automatic code loading.** A feature specification defines data and behavior. Opening an item never downloads a plugin. Give helpers, AI agents and integrations only their permitted operation or result. Sharing the root would expose every item it can decrypt.
- **Service approvals follow write access.** Every writer can [answer a service request](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/approvals.md#who-can-answer-in-a-shared-vault). Administrative roles govern separate changes. Owners can require additional authorization at the host or provider and keep sensitive credentials in a separate vault.
- **Operators coordinate their hosts.** Each host counts its own uses. Operators who need a shared limit or failover can use their own infrastructure. The [service protocol](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/services.md#running-multiple-hosts) keeps vault checks and one-use approvals mandatory. One host handles each scheduled change.
- **Storage is replaceable.** A synced folder or peer that stores boxes only still needs a [register](https://github.com/defensestation/ds-vault-contracts/blob/main/format/core/storage.md#register) elsewhere. Document which network and usage metadata each backend observes. Keep secret operations and provider credentials on a trusted host under the owner’s control.

## How to start

- **Building an engine?** Try the [first core read](tutorials/core-reader.md). The inventory test returns metadata for verified items. The secrets edit test checks that a client can change one application secret in a vault containing other item kinds.
- **Building a complete app?** The existing Reader, Writer, Key holder and Host requirements still apply to those claims. Run their full suites. A single successful edit says nothing about concurrent edits or recovery after a crash.
- **Testing different implementations?** Run the [interoperability suite](https://github.com/defensestation/ds-vault-contracts/blob/main/conformance/interop.md) across two or three builds. Report their versions, shared dependencies and roles.
- **Changing the project?** See [where to put a new rule](decisions/core-and-features.md). Edit the contracts first and regenerate the skill copy.

The client repository above is proposed. The verifier and examples use public synthetic data. Production apps and third-party review remain separate work.

[Back to DS Vault](../README.md)
