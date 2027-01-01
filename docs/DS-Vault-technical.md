<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg">
  <img src="../assets/logo.svg" alt="DS Vault logo" width="96" height="96">
</picture>

# DS Vault

## Technical overview

**By Defense Station · Technical paper · December 2026**

</div>

**One vault for every secret.** A password manager, a secrets service and a signing service all need to answer the same question. Who can do what with this value, and how does the next device know the answer is still current?

DS Vault v1 defines an encrypted format and a set of protocols that separate the app holding the keys, the service keeping the data and the software requesting an operation. The owner can choose each independently. The test of that design is whether a second implementation can verify the first one’s work and safely make the next change.

## 1. Why separate those responsibilities?

Four different failures shaped the design. Each puts a different requirement on the client.

- **Someone copies a backup.** In 2022, [LastPass reported](https://blog.lastpass.com/posts/notice-of-recent-security-incident) that a stolen backup included readable website addresses alongside encrypted passwords. DS Vault encrypts item names, destinations and folders. Storage still observes sizes and timing.
- **Someone controls the server.** [Researchers at USENIX Security](https://www.usenix.org/conference/usenixsecurity26/presentation/scarlata) studied what a malicious server could do to three cloud password managers. A DS Vault client checks changes against its own accepted history. It also needs a way to detect a server showing different histories to different clients.
- **Someone changes the software.** In April 2026, [Bitwarden reported](https://community.bitwarden.com/t/bitwarden-statement-on-checkmarx-supply-chain-incident/96127) a malicious command-line package on npm. It found no evidence of access to user vault data. The incident illustrates why owners may want different client suppliers and independent update decisions.
- **Someone reads process memory.** [HashiCorp’s security model](https://developer.hashicorp.com/vault/docs/internals/security) identifies this risk for a running server. DS Vault requires service callers to encrypt cached credentials in RAM between uses. Reading an entire process can also expose active plaintext or usable keys. Section 9 explains where isolation helps.

This paper follows one database credential through storage, an edit, a service request and recovery. It uses the public [v1 contracts](https://github.com/defensestation/ds-vault-contracts) and synthetic test vault.

## 2. How a client finds one secret

The orders service knows the ID of its database credential. To return the current value, the host must follow the stored links, verify access and unlock the right item version.

### The storage path

A **box** is a sealed object addressed by a SHA-384 digest of its bytes. A **locker** is a logical collection. Its index, items and files can occupy many boxes. The current tip lives in a [register](https://github.com/defensestation/ds-vault-contracts/blob/main/format/core/storage.md#register).

| Object | What the client learns |
|---|---|
| Register, 64 bytes | An 8-byte swap counter and a tip made of an 8-byte entry number and a 48-byte digest |
| History entry | The previous entry, the owner record and the signatures authorizing this change |
| Owner record | Which devices can write or read, which approvals count, the recovery and storage policies, and the cover digest |
| Cover sheet | Locker names and book links, control and folder links, activity heads and optional sharing data |
| Control box | Device keys, applications, permissions, approvals, receipts and retained trash |
| Locker’s book | A stable item ID, display metadata and a link to a specific item version |
| Item | The protected fields, security revision and links to any file pieces |

The client verifies the chain from a trusted starting point and checks each signer against the preceding state. It matches the cover to the latest applicable signed head. An administrative change can advance history without replacing the cover.

### The key path

The root is 32 random bytes. The default personal unlock combines a password-derived value with a device secret to open a local box containing the root. A fingerprint or security key can authorize use of the device secret. Changing the device password offline replaces this box and leaves the root unchanged.

The [key schedule](https://github.com/defensestation/ds-vault-contracts/blob/main/format/core/keys.md) derives separate keys for the cover, control data and ordinary lockers. A locker key opens its book and derives a wrapping key for each item ID and version. That key unwraps the random data key for the item version. An extra lock requires another secret to open the locker key slot.

## 3. One edit, five new boxes

The sample vault includes a login, a key handle, three passkeys, a note with two attachments and an application secret called **Orders database**. A secrets client edits that last item. It has no reason to sign in to a website or rewrite an attachment.

In the [published fixture](https://github.com/defensestation/ds-vault-contracts/blob/main/format/format.json), compare the initial register with the change called `mixedSave`. History advances from entry 42 to 43. The cover sequence advances from 7 to 8. The database item retains its ID, while its version and security revision both advance from 1 to 2.

| New box | Sealed size | Reason for writing it |
|---|---|---|
| Item | 4 KiB | The new value has a fresh data key |
| Book | 64 KiB | The same ID now links to the new version |
| Activity page | 16 KiB | The saving device records the edit |
| Cover sheet | 16 KiB | The book and activity links changed |
| History entry | 32 KiB | The signed change commits to the updated cover |

**The five new boxes total 132 KiB.** All six other book entries remain byte-for-byte identical. The attachment pieces contribute zero new bytes. This is the padded size of one synthetic change, before replication, verification reads or transport overhead. A different edit can require different boxes.

### Why there are several counters

The register slot arbitrates concurrent swaps. The history number orders changes. The cover sequence identifies a content snapshot. The item version selects the encrypted data. The security revision tells a host whether an existing permission still applies.

Suppose two logins share the name “Bank”. A rename can update the book while leaving the encrypted item unchanged. An app that looks up the item by display name could silently overwrite the other login. The verifier retains both IDs and refuses an ambiguous single-name lookup.

### What a storage provider must confirm

This fixture requires two copies across two stores. Each counted store must return all five new boxes with the expected digests. One complete store and four successful writes at the other are insufficient. Only after verification may the client try to move the register.

## 4. What a successful save means

Imagine the laptop and phone both read history entry 42. Each prepares a valid successor. Both can upload boxes. Which version should the next device accept?

### The commit point

The writer supplies the register slot it read and the proposed tip. An honest register checks the slot, replaces the tip and increments the slot in one atomic operation. At most one proposal based on that slot can succeed. The unsigned slot is a concurrency mechanism. A higher slot alone never makes a history trustworthy.

| What the client sees | Required response |
|---|---|
| Another device won the swap | Verify the winning history. Reapply a nonconflicting edit or show the conflict. |
| The reply disappeared | Check history for the attempted save before promising failure or retrying. A slow swap may still arrive. |
| The same tip on a second sync | Reuse the verified head or retrieve it through the accepted chain. Check the cover again. |
| A lower entry number | Refuse the rollback. Keep the last accepted version. |
| A different digest at the same entry number | Refuse the conflicting history and warn the owner. |

### A signed history can still be old

A new device needs a trusted starting point from pairing or an independent current view. A dishonest register can maintain two internally valid histories. Comparing tips and their ancestry can expose the split. Isolated devices may never discover it. This matters for any claim that an approval can be spent only once.

### Choosing storage

A local folder can serve both roles if it implements a durable atomic swap. An object store or peer can keep boxes while another service runs the register. A Git mapping requires protections against rewritten history. A synchronized folder alone provides no evidence that two devices agreed on one winner.

The store can observe access times, sizes and object reuse. The register sees updates. A network observer may correlate both. In the five-box example, encryption hides the database name and password while leaving a distinctive pattern of writes. Padding changes the sizes an observer sees. It does not conceal an entire save.

## 5. What should a caller be allowed to keep?

The orders program may need a database password. The build system may need a signature. An assistant may need the status of a shipment. The right permission depends on what the caller should possess after the request ends.

| Operation | Result for the caller | Consequence of revocation |
|---|---|---|
| Read a credential | The value itself | Copies may survive. Change it at the provider to invalidate them. |
| Deliver a secret | A package for one recipient | A recipient who kept the package and key can still open it. |
| Sign a message | A signature | Revoking access does not invalidate an existing signature. |
| Send a web request | The permitted response | The remote action and any returned data may persist. |

### Checking a standing permission

The [host](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/services.md) holds the root. The caller has a separate connection credential and requests an operation by item ID. The host checks the application, activation, item, action, expiry, use limit, security revision and vault epoch. A remote connection can prove possession of a credential without proving which executable holds it.

Return to the edit at entry 43. A standing permission bound to security revision 1 no longer fits revision 2. An ordinary credential change can therefore interrupt a service. A [scheduled rotation](https://github.com/defensestation/ds-vault-contracts/blob/main/format/features/secrets.md#changing-a-secret-on-a-schedule) has its own procedure for staging the new value, updating the provider and preserving authorized access.

### Two clocks govern different risks

A host must verify the register in each unlocked session before serving protected requests. It can reuse that check for less than 60 seconds. A failed refresh blocks protected requests by default. For transport outages only, the owner can allow eligible standing permissions for up to 900 seconds from verification. Rollback or invalid history cancels that option.

A caller can cache a credential returned by `get` for 60 seconds by default. Only the owner can set a different lifetime of 1 to 3,600 seconds. A cache hit never extends the deadline.

**Example.** A host checks at second 0 and returns a password at second 59. Its next register check at second 60 sees a revocation. The caller’s default cache can still hold that password until second 119. A malicious caller may keep it longer.

## 6. One approval, one operation

A release job has permission to ask for a signature. A person approves a specific release message. The job then sends the exact message and approval reference. What if the host crashes after receiving it?

### Spend before acting

The [approval protocol](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/approvals.md) binds the application, item, action, nonce and request digest. The host validates the request, removes the approval and creates a receipt in one committed save. Only then can it sign. A changed message needs fresh approval.

| Failure point | What the next host can infer |
|---|---|
| Save was definitely refused | No operation was authorized by that attempt. Recheck the current state. |
| The swap reply was lost | Resolve the commit from verified history before acting. |
| The spend committed, then the host crashed | The approval is gone. The operation might never have run. |
| The operation completed but no reply arrived | The result is uncertain to the caller. Never repeat the operation on that approval. |

This provides at-most-once use on a single consistent history with correct hosts. A receipt can prove that an approval was spent without proving that a remote service completed an action. A forced retry on another host cannot resolve that uncertainty.

### A concrete request from an AI assistant

Suppose an assistant needs shipment 314. The owner permits a [web request](https://github.com/defensestation/ds-vault-contracts/blob/main/format/features/web-requests.md) using `GET` on the exact path `/shipments/314` at `courier.example`. The host adds the credential and filters known representations of it from the reply. A hostile endpoint could still encode the secret another way. A request to `DELETE` the shipment falls outside this rule. The host must refuse to follow redirects.

If approval is required, the digest covers the method, URL, headers and body. Changing any of them changes the request. An allowed endpoint can still disclose sensitive information or trigger side effects. Its behavior is part of the trust decision.

### Whose decision counts?

Any vault writer, including a host with write access, can answer a service approval request. History identifies the signing device. It cannot establish who sat at the keyboard. A deployment requiring a separate human approver must enforce that additional restriction on every permitted path.

## 7. Replacing every device without losing data

Reading a vault, authorizing a new writer and reconstructing missing data are separate problems. Recovery succeeds only when the client can satisfy all three.

### Recover the key and the authority to save

A personal kit reconstructs the root from two halves. The location card identifies the register and stores. The recovery credential authorizes a replacement writer. The second personal profile also requires an independent approval key.

Family recovery requires two of three trustees. Business requires three of five. Trustees check the owner and replacement device, notify contacts and wait before releasing shares. Enough trustees acting together can reconstruct the root. The waiting period depends on their clients following the procedure.

### Why checking the replacement alone fails

Imagine a note with a two-piece attachment. Every index and the first piece are intact. The second piece is missing. A client could create a perfectly consistent replacement vault simply by omitting that file. Verifying the replacement would never reveal the omission.

The [complete recovery rule](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/recovery.md#complete-recovery) starts from the authenticated old cover. The client must check all required links, including retained trash, every activity page and every file piece. A closed extra lock is carried forward. Verify its visible book and trash links and identify the hidden contents as unchecked.

- **One good copy exists.** Use it, even if another store has a damaged copy. The new vault must still meet the configured storage policy.
- **A store is unreachable and no good copy is available.** Wait or retry. An outage is insufficient evidence of loss.
- **All stores have answered and no copy verifies.** Stop before offering replacement sheets. Leave the register unchanged. With no surviving writer, a matching backup is required.

Recovery (action 7) cannot authorize discarding missing data. A surviving writer can use action 5 separately with owner and loss approvals. Recovery must then start again from the updated tip.

### After the change

The replacement device becomes the only writer. It blocks the old devices and replaces the root. Retained extra locks are marked exposed until renewed. A device that already knew a locker key may still have it. A new root cannot revoke plaintext that someone copied earlier.

## 8. What the cryptography covers

The format selects standard primitives and specifies how clients combine them. The table identifies the standards for the individual components.

| Job | Method | Standard |
|---|---|---|
| Encrypting data and detecting changes | AES-256-GCM | [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) |
| Deriving the password component | Argon2id | [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) |
| Making separate keys from one main key | HKDF with SHA-384 | [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869) |
| Sending a secret to someone | ML-KEM-1024 together with X25519 | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748) |
| Vault history signatures | ML-DSA-87 | [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) |

**Context matters.** Where applicable, a box is bound to its vault, type, object ID and version. Reusing a valid box under the wrong context must fail.

**Sharing uses two mechanisms.** The [v1 construction](https://github.com/defensestation/ds-vault-contracts/blob/main/format/core/encoding.md#two-methods-for-every-sealed-key) requires both ML-KEM-1024 and X25519. It protects the package separately from the network connection. The combination is specific to DS Vault. The standards for the individual mechanisms do not certify the design.

### What a copied package reveals later

The package remains sealed if the network session is later exposed. Clients must reject a missing component. Vault history uses ML-DSA-87. A [service signature](https://github.com/defensestation/ds-vault-contracts/blob/main/format/features/key-operations.md) uses the algorithm of the selected signing key.

The recipient’s identity matters just as much. Both parties must authenticate public keys through a channel they trust. A correctly encrypted package sent to the wrong key still reaches the wrong party. Someone who later obtains the recipient’s private keys and an old package may be able to open it.

### Three keys, three different decisions

The root opens ordinary vault data. A device signature identifies a key. The owner record determines write access. A separate approval key can authorize a specific administrative change. For example, a team can delegate the membership role to IT, allowing it to co-approve enrollment without giving it the root. A membership signature alone grants no read access.

Every member holding the root can read ordinary items, including a member who cannot save. Use separate vaults for separate audiences. A read-only storage login also limits what that member can delete or overwrite at the provider.

## 9. Protecting secrets while software runs

The orders service needs a database password. The build job needs a signature. If either process is compromised, what can the attacker read or make it do?

### What v1 requires

The [service host](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/services.md#what-each-side-trusts) runs apart from its callers. A host reporting `locked` must have no root in memory. A signing request returns a signature. A successful `get` hands the caller a credential it can copy.

A caller retaining a credential between uses must follow the [encrypted cache rules](https://github.com/defensestation/ds-vault-contracts/blob/main/format/features/secrets.md#protecting-cached-values). Authenticate the item and expiry with a separate, short-lived cache key. Decrypt only for the operation, clear mutable plaintext promptly and discard the entry and key on expiry, failed login, lock or close. Skip caching if these conditions cannot be met.

### What the example demonstrates

The [example cache](https://github.com/defensestation/ds-vault-skill/blob/main/ds-vault/examples/service_cache.mjs) uses a fresh AES-256-GCM key per entry. Web Crypto prevents export through its API. The caller still holds a usable key handle. Copying ciphertext alone does not reveal the password. Code controlling the process may use the handle or capture the password during login.

Fourteen local tests cover the service cache and caller. Closing clears active callback buffers and rejects late results, even after reopening. It cannot recall a copy the caller made. The cache deadline places no time limit on the unlocked host’s root.

### Required protections during use

- **Isolate the root.** Keep network access and callers outside the key holder’s OS or device boundary. Use [hardware-backed protection](https://developer.android.com/privacy-and-security/keystore) where supported. A hardware check at unlock cannot protect a root later held in app memory. An optional separate signer can enforce its own policy on each request.
- **Limit plaintext lifetime.** Clear mutable buffers on success, cancellation, failure and lock. Where supported, lock sensitive pages in memory and exclude them from crash dumps. [OWASP’s memory guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html#25-handling-secrets-in-memory) explains why clearing one buffer cannot account for every copy.
- **Reduce timing leaks.** Use maintained libraries with [constant-time secret operations](https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/secure-coding/mitigate-timing-side-channel-crypto-implementation.html) where applicable. Test the shipped build on target hardware. Shared caches, power use and physical signals need separate evaluation.

The [runtime rules](https://github.com/defensestation/ds-vault-contracts/blob/main/format/core/runtime.md) require evidence for each build and target. Lean checks which findings the model accepts and proves that a closed session’s outstanding requests cannot later return values. The proof assumes accurate findings. It cannot establish physical erasure or resistance to side channels.

## 10. How the design compares

Many of the operations are familiar. The useful comparison is where each system places the keys, the authority to act and the responsibility for keeping data usable.

| Existing capability | How DS Vault approaches the same job |
|---|---|
| [1Password Secret Key](https://support.1password.com/secret-key-security/) works with an account password. | Default personal unlock combines a password-derived value with a device secret. Each device can replace its local unlock password offline. |
| [AWS KMS Sign](https://docs.aws.amazon.com/kms/latest/APIReference/API_Sign.html) signs through an API using a selected key. | A vault host checks an application’s permission and can require a committed approval for the exact message. |
| [Vault Transit](https://developer.hashicorp.com/vault/docs/secrets/transit) offers cryptographic operations to applications. | A DS Vault host exposes selected operations to callers. The same underlying format can also hold logins, files and credentials. |

These are comparisons of specific operations. DS Vault defines its own protocol. An existing provider needs an adapter, a decision about key custody and tests against the provider. A reference to a provider-held key cannot make that key portable.

### Where identity and policy fit

An identity provider can authenticate a caller. A policy engine can impose additional restrictions. The vault host still checks its own permissions. The destination service separately enforces the rights attached to its credential. Changing a vault rule never rewrites an external IAM policy.

Two hosts that each allow 100 signatures per hour can together issue 200. An organization needing a single budget must route the operation through one host or enforce a shared counter on every path. Only one host should run a scheduled credential change.

### What an owner can replace

A compatible client can use the same encrypted records and signed history. A different store can keep the boxes after the move is verified. Replacing a trusted host is harder. Retire old access, renew credentials it may have copied and recheck the deployment’s identity and policy bindings.

The central question for an implementation is which decisions a new client can verify from the vault alone and which still depend on the surrounding service.

## 11. Evidence and limits

All reported results use synthetic data. Our team wrote the fixture generator and reference verifier.

### Local results

- Go reproduced the distributed fixtures byte for byte. The Node.js verifier passed 862 format checks, including invalid inputs.
- The reference reader passed 320 core checks, including an unchanged second sync. Four separate recovery tests cover missing or damaged pieces, backup restoration, missing activity pages and closed lockers.
- Lean checked 461 named theorems. The [model guide](https://github.com/defensestation/ds-vault-contracts/blob/main/REVIEW.md) maps the claims to models and assumptions. For example, the recovery proof assumes accurate storage observations and authenticated source links. It cannot verify an application’s traversal of those links.

The [interoperability driver](https://github.com/defensestation/ds-vault-contracts/blob/main/conformance/interop.md) ran with scripted responses and signed examples. Recovery across independently built apps remains untested.

### What a successful test means

These cases illustrate the expected outcomes across fourteen drivers. Each implementation runs the drivers for the capabilities it claims.

| Input or event | Expected behavior |
|---|---|
| Different message, same approval | Refuse the request |
| Failed approval spend | Produce no signature |
| Crash after a successful spend | Refuse a second use |
| Replay of an older tip | A device with a later accepted tip stops |
| Concurrent edits to one item | Surface the conflict |
| Competing swaps on one slot | Exactly one succeeds |
| Swap from a stale slot | The tip stays unchanged |
| Crash during a swap | Return the complete old or new value |
| Wrong bytes for a box digest | Reject the copy |
| Missing enrollment approval | Refuse the new device |

### What is outside these results

The storage checks ran on one computer. They do not measure network partitions, real provider durability or large-vault performance. The cache tests do not measure resistance to process compromise or side channels.

## 12. The test of an independent implementation

Suppose one team builds a password manager and another builds a secrets service. Neither imports the other’s code. Can the service update the orders password without damaging the first team’s passkeys or files? Can the password manager then recover the resulting vault after a device is lost?

### Build the smallest useful client

Start with the [sample reader](https://github.com/defensestation/ds-vault/blob/main/docs/tutorials/core-reader.md). Read the same vault twice, first without the extra locker secret and then with it. Implement the inventory operation in your own language and run the same tests. A writer must also preserve unfamiliar optional fields and leave unrelated items intact.

The [AI skill](https://github.com/defensestation/ds-vault-skill) includes an offline copy of the rules, examples and test drivers. The drivers can also run independently. Declare which capabilities you support, which cases you ran and which remain untested.

### Reproduce the edit in section 3

1. Load [the public fixture](https://github.com/defensestation/ds-vault-contracts/blob/main/format/format.json) with its supplied accepted record and tip. Open the extra locker. Record each book entry by item ID.
2. Add the five boxes in `mixedSave.boxes` to the test store under their digests. Use `mixedSave.tip` as the proposed successor. Verify entry 43 against the accepted history.
3. Compare the old and new books by ID. Check that the Orders database link and revision changed, all six unrelated entries stayed identical and the attachments still open.
4. In a disposable copy, remove the second piece of the larger attachment. Confirm that recovery stops with the register unchanged. Restore the original piece and try again.

The [conformance guide](https://github.com/defensestation/ds-vault-contracts/blob/main/conformance/README.md) identifies the checks for each claim. Report the contract revision, software versions, shared dependencies, capabilities and skipped tests. Run the exchange again with the implementations in opposite roles.

### Who controls updates?

Each [official release](https://github.com/defensestation/ds-vault-contracts/blob/main/RELEASES.md) requires a publisher signature over the release ID and the lock covering the format, conformance tools, Lean sources and skill. A builder may require a second signature from a reviewer of its choice. A release signature never authorizes a format migration.

**The goal is continuity.** If the first team stops shipping software, the second team should still have the information needed to verify the owner’s history, preserve unfamiliar records and make the next authorized change.

*See the [plain-language overview](https://github.com/defensestation/ds-vault/blob/main/docs/DS-Vault-overview.md), [licensing guide](https://github.com/defensestation/ds-vault/blob/main/COMMERCIAL.md) and [private security reporting instructions](https://github.com/defensestation/ds-vault/blob/main/SECURITY.md).*
