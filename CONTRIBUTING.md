# Contributing

**Your work should earn you something.** Companies that help build DS Vault can earn permission to use it in the products they sell.

## Where to contribute

- **This repository** holds the introductory and technical papers, architectural decisions and tutorials. Point to the section that needs clarification and show what a reader might misunderstand.
- **[Contracts](https://github.com/defensestation/ds-vault-contracts)** holds the format, conformance tests and Lean models. For a disagreement between clients, include the revision, capability, smallest synthetic example and expected result.
- **[Skill](https://github.com/defensestation/ds-vault-skill)** holds the AI instructions and examples. Change shared rules in the contracts first so the offline copy stays consistent.

Please use the [private reporting instructions](SECURITY.md) for security issues.

## What you can earn

| What you contribute | What we may offer |
|---|---|
| A fix or an improvement that we accept | Your name on the contributors list |
| A real security problem, reported privately | Public thanks, and free commercial permission for one product for a year |
| A storage plugin or part of an app that you keep up to date | Free commercial permission for one product, for as long as you maintain it |
| Major work over time | A partner agreement that can cover several products, and a say in our plans |

**How it works**

- **We decide each case, and confirm it in writing.** A contribution doesn't give you commercial permission by itself.
- **Agree first.** If you want permission in return for larger work, ask us before you start. Use the steps in [COMMERCIAL.md](COMMERCIAL.md#how-to-ask).
- **What your customers already have stays allowed.** If a permission ends, they can keep using the versions you gave them while it was active.

You don't need any of this to use DS Vault [inside your own company](COMMERCIAL.md#inside-your-company). That is free.

## What helps most

- **Review.** Find a mistake in [the rules, the proofs or our claims](https://github.com/defensestation/ds-vault-contracts/blob/main/REVIEW.md).
- **Storage plugins** for more services and languages.
- **Tests** that catch a mistake ours miss.
- **Clearer writing** and translations.

## How to send a change

1. **Open an issue first** for anything bigger than a small fix.
2. **Check your change.** For documentation, preview the Markdown, follow the links and run any changed examples. Keep each paper’s PDF in sync with its Markdown. For code, run the relevant repository tests. Include results and any checks you skipped.
3. **Use made-up data only.** Never include a real password or key.
4. **Say if an AI agent wrote it.** That's welcome. You are still responsible for the change.
5. **Sign the contributor agreement.** We'll send it to you before we accept your first change. You keep the ownership of your work, and allow us to offer it under all our licences, including paid ones.

**Found a security problem?** Report it [privately](SECURITY.md), not in an issue or a pull request.
