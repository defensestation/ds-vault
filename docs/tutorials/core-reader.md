# Open a sample vault

Read a sample vault with six visible items and one locked item. A **locker** groups items inside a vault, and this one needs its own secret. Then open the seventh item with the extra locker secret. Both reads use the same vault and leave it unchanged.

**Use only the supplied test data.** The sample contains public keys and public copies of their private counterparts. Never substitute a real vault or personal credentials.

## Follow the links

```text
Register → latest history entry → owner record → cover sheet
                                                ├─ locker → book → item → file pieces
                                                ├─ control box
                                                ├─ folders
                                                └─ activity logs and optional sharing data
```

The register tells you where to start. The owner record tells you who may save. The cover sheet tells you where to find each locker. Its book maps an item ID to an encrypted item version. The root key lets the reader derive keys for ordinary lockers. An extra lock still needs a separate secret.

## Before you run anything

The executable examples live in [ds-vault-contracts](https://github.com/defensestation/ds-vault-contracts). Use a reviewed checkout of that repository. For an official release, [verify its signature](https://github.com/defensestation/ds-vault-contracts/blob/main/RELEASES.md) before running code.

Open a terminal at the **contracts repository root**, where you can see both `format/` and `conformance/`. Use Node.js 20 or later and OpenSSL 3.5 or later. The example uses a POSIX shell. No package installation or storage account is needed for the sample.

```sh
node --version
openssl version
node conformance/bundle.mjs
```

The last command compares the test files with the included checksums. It can catch a mixed checkout. It cannot verify who published it. If your shell finds an older OpenSSL, set `OPENSSL` to the full path of the newer executable.

## Read one vault

```sh
node --input-type=module <<'JS'
import {readFileSync} from 'node:fs';
import {readInventory, un} from './format/reader.mjs';
const f = JSON.parse(readFileSync('format/format.json'));
const input = {
  vault: un(f.vault), root: un(f.root), store: f.store,
  accepted: {tip: un(f.accepted), record: un(f.acceptedRecord)},
  tip: un(f.register).subarray(8)
};
for (const extra of [undefined, un(f.extraSecret)]) {
  const {number, items, closed} = readInventory({...input, extra});
  console.log(String(number), items.length, closed);
}
JS
```

You should see these two lines.

```text
42 6 [ 'Sensitive' ]
42 7 []
```

The columns show the history entry number, accessible item count and names of closed lockers.

The first eight bytes of the register are its swap counter. The rest is the tip. The reader verifies the history from the accepted record to entry 42 and checks the linked objects. With the root alone, six items are accessible and **Sensitive** remains closed. With its extra secret, seven items are accessible. No save took place, so the entry number stays 42.

The inventory hides item values from the output. The process itself holds the root and opens accessible records. Use a [service request](https://github.com/defensestation/ds-vault-contracts/blob/main/format/protocols/services.md) when a caller should receive just one permitted result.

## Try the adapter

```sh
node conformance/scripts/test-client.mjs --group core -- node conformance/reference/core-adapter.mjs
```

The reference adapter passed 320 checks. The total can change as we add tests. Look for zero failures and a passing result.

The driver starts a fresh process for each request. It also tries missing boxes, changed bytes, invalid history and an edit to a different item. Replace the command after `--` with your program to check your own implementation. See the [adapter fields and test groups](https://github.com/defensestation/ds-vault-contracts/blob/main/conformance/README.md).

If you share a result, include the contracts revision, your app version, the test group, any skipped cases and your Node.js and OpenSSL versions. Use [private reporting](../../SECURITY.md) for security findings.

[Project structure](../project-structure.md) · [Back to DS Vault](../../README.md)
