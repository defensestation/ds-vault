# Code is cheap. Share the constraints.

What would happen if the app that holds your passwords disappeared tomorrow? Could another team build a reader, tell whether your vault had been changed and recover it without asking the original vendor for help?

That is the test we want DS Vault to pass.

## Start with what every app must agree on

A family might want a simple phone app. A company might want a command-line tool running on its own machines. Both need to agree on what a valid save looks like, which device can make it and what happens when storage returns an older version.

Consider a vault with two logins both named “Bank”. An app may display them however it likes. If it uses the name to choose which password to overwrite, it can silently change the wrong one. A shared rule gives each item a stable ID. A shared test gives both logins the same name and checks which one changed.

That is what we mean by a constraint. It leaves room for different products while giving their builders a precise way to catch the same mistake.

## What we share

- The [format and protocols](https://github.com/defensestation/ds-vault-contracts/tree/main/format) describe the bytes, authority checks and operations that clients can support.
- The [test suite](https://github.com/defensestation/ds-vault-contracts/tree/main/conformance) supplies synthetic vaults, expected results and cases a client must refuse.
- The [Lean models](https://github.com/defensestation/ds-vault-contracts/tree/main/proofs) make assumptions explicit and check statements about the rules.
- The [AI skill](https://github.com/defensestation/ds-vault-skill) helps an agent choose the relevant rules, build a client and run the same tests a human developer can run directly.

You can [open a sample vault](docs/tutorials/core-reader.md) without an account, a hosted vault or an AI agent.

## Who decides what runs

Our aim is for independent clients to work together without a single update channel. You can choose a builder, keep a verified version and decide when to update. Official releases require a Defense Station signature. You can also require a reviewer you trust. A signature gives the publisher no authority to change your vault.

An update to one client can still harm everyone who installs it. Different clients may also share libraries, generated code or a mistake in the specification. Independent implementations and public review help us find disagreements.

## What a passing test means

An agent can produce a convincing interface quickly. It can also log a secret or leave a key in a crash report. Even an app that passes every public test needs review of how it handles secrets on the actual device.

We want our own clients to meet the same requirements as anyone else’s. When a builder finds a mistake, a new regression test can help every implementation check for it.

## Is this open source?

DS Vault is source-available. The [licences and commercial terms](COMMERCIAL.md) cover personal and noncommercial use, internal company use and permission for commercial distribution or hosting. [Contributors](CONTRIBUTING.md#what-you-can-earn) can earn written commercial permission through their work.

[Back to DS Vault](README.md)
