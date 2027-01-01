# One format, optional capabilities

**Decision** — keep rules, examples of valid and invalid data, verification programs and drivers together in [contracts](https://github.com/defensestation/ds-vault-contracts). The installable skill ships a checked copy. Builders can use the same tests directly.

## Where to change something

1. Would two clients disagree about whether a vault change is valid? Put the shared representation or verification rule in core. For example, a client accepting a role change must check its approvals even if it has no administration screen.
2. Does the change describe what to do with a verified item? Put it in features. A passkey operation and a request to use a signing key have different requirements.
3. Does it involve another program or person? Put the exchange in protocols. Keep concrete identity providers, policy engines and browser APIs in implementation adapters.
4. Is it about storing boxes or updating the register? The common interface belongs in core. A specific mapping belongs in backends.
5. Is it a screen or a deployment choice? Keep it in the product implementation. A release of a client does not silently change the rules for other builders.

## Example

A secrets client changes a database value in a locker that also holds a passkey. It verifies the current history and records, updates the secret and its book link, and preserves the passkey entry and ciphertext. The client need never answer a browser sign-in request. If a later migration would require rewriting data it cannot preserve, it stops.

This split is organizational. Code with access to a root can read the data the root opens. Keep unrelated integrations outside that process and give them a limited request interface.

[Project structure](../project-structure.md) · [Open a sample vault](../tutorials/core-reader.md)
