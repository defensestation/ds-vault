<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg">
  <img src="../assets/logo.svg" alt="DS Vault logo" width="96" height="96">
</picture>

# DS Vault

## One vault for every secret

**By Defense Station · Plain-language overview · December 2026**

</div>

**Your secrets don’t need a middleman.**

Think about the last password you changed. You chose the password. You chose who could use it. But who chose the software that will open it five years from now?

Your family’s logins might be in a password manager. The passwords that run your business might live in a cloud service. The key your team uses to sign software might be in a third system. In each case, you have to ask the same question.

**If the company behind this service disappeared tomorrow, could I still use what’s mine?**

DS Vault is our proposal for making the answer yes. We publish the rules for storing a vault, checking its history and deciding who can use each secret. Different people can build the software that follows those rules. You choose whose app to trust, where the encrypted data lives and when to update.

## What it means to own a vault

Imagine you like the password manager on your phone, but its maker stops supporting your laptop. A developer builds a desktop app that understands the same vault.

You check the new app and authorize the laptop from your phone. The laptop reads your encrypted vault where it already lives. You don’t have to export a readable list of passwords, import it somewhere else and wonder whether the two copies still agree.

Now imagine the storage company raises its prices. You could keep both apps and move the encrypted data instead. The apps would check the new copies before switching over.

**Those are two separate choices.** You can keep your app when you move your data. You can keep your data when you change your app.

*These examples describe how compatible apps should work. The sample vault contains only public test data.*

## What should a program be allowed to keep?

Maya runs a shop. She pays suppliers online, sells through a website and uses an AI assistant to track deliveries. A developer maintains the site. Which of them needs a password, and who can get the job done without ever seeing one?

### Maya signs in to her bank

Her browser asks for the login that matches the bank’s address. Maya approves and the page receives the password. A lookalike site outside the saved matching rules gets no password. If she uses a passkey, her app can answer the bank’s sign-in challenge while keeping the private key.

Maya also shares the shop’s utility accounts with her business partner. They keep those logins in a separate vault. A partner with read-only access can still copy a password they can see.

### The shop opens for business

The online store needs a password to connect to its database. It asks a trusted vault app for that one credential. It gets no list of the other accounts.

If the store keeps the password between uses, DS Vault requires it to encrypt that copy even in memory. The default time limit is one minute. The store still sees the password when it logs in.

If the shop’s software is compromised, Maya can revoke access and change the database password. Revocation alone cannot take back a copy.

### The developer ships an update

The developer asks Maya to sign a message identifying the new release. Maya checks the request and approves it once. The vault app records the approval as spent before signing. Change the message and the approval no longer fits.

The vault app sends back a signature the developer can publish. The signing key stays with the vault app.

### The assistant checks a delivery

Maya lets her assistant look up one shipment through the courier’s service. The vault app checks the allowed destination and request, adds the credential itself and returns the answer. A request to cancel that shipment falls outside the permission.

The assistant can still see the address in the answer if the courier includes it. Maya has to decide whether it should see that too.

**When a result is enough, hand over the result and keep the key.**

## Why split the jobs?

The company keeping your encrypted files and the developer updating your app have different kinds of access.

In 2022, [LastPass reported](https://blog.lastpass.com/posts/notice-of-recent-security-incident) that someone copied a backup containing encrypted passwords alongside readable website addresses. A list of the banks, clinics or services you visit can reveal a lot by itself.

In April 2026, [Bitwarden reported](https://community.bitwarden.com/t/bitwarden-statement-on-checkmarx-supply-chain-incident/96127) that a malicious version of its command-line tool was briefly available through one download channel. The company found no evidence of access to users’ vault data.

### What storage sees

Your device encrypts logins, website addresses and files. Storage sees sizes and timing. It can withhold a file or return an old copy. Your app checks the signed history against the last version it accepted.

Pairing gives a new laptop a trusted starting point. Comparing devices’ records can expose conflicting histories.

### What the app sees

An encrypted copy alone won’t reveal the shop’s password. Someone controlling the shop’s software could see it during login. Someone controlling the unlocked vault could also use the keys available to it.

The rules require apps to isolate the part that holds the main key and clear temporary secrets after use. They must use available hardware protection. Even small differences in response time can give away clues, so developers must test for timing leaks. These precautions limit exposure. They cannot make a compromised device safe.

Defense Station must sign each official release of the rules and tests. Builders choose which version to use. The owner must approve any incompatible change to the vault format.

### What other services already do

[1Password](https://support.1password.com/secret-key-security/) combines a password with a secret the provider never receives. [AWS KMS](https://docs.aws.amazon.com/kms/latest/APIReference/API_Sign.html) can sign a message for a program while keeping the signing key. Our goal is to give independent developers one set of rules for building both kinds of service around the same vault.

### What about a copy kept for years?

Someone could record an encrypted message today and try to read it years later. When you share a secret, DS Vault encrypts the package itself. It combines a widely used method with [one designed for the era of quantum computers](https://csrc.nist.gov/pubs/fips/203/final). Anyone who receives and saves the secret can keep it regardless of the encryption used to deliver it.

## If every device is gone

Suppose Maya’s shop floods. Her phone and laptop are gone. Her encrypted backup is off-site. What does she need to get back to work?

- **A way in.** For personal recovery, both halves of her kit restore the main key. A location card tells the new app where to look. The separate recovery key lets her authorize a replacement device. Some setups require another approval key.
- **Or people she trusts.** Family recovery requires two of three people. Business recovery requires three of five. They check who is asking and wait before releasing their shares. Enough of them acting together can also reconstruct the main key. Choose them carefully.
- **A complete copy of the data.** If a required file piece is missing, the app tries the other stores. An outage calls for a retry. If every copy is lost and no device that can save survives, Maya must restore the piece from a backup before recovery can finish.

A locker with its own extra lock can stay closed. Its contents remain unchecked until Maya opens it with its separate secret. **Keep a backup of the encrypted data apart from the recovery material.** A kit can restore a key. It cannot recreate a file.

### Could someone else build the app?

We share the [rules, proofs and tests](https://github.com/defensestation/ds-vault-contracts) so a developer can work independently. Our [AI skill](https://github.com/defensestation/ds-vault-skill) helps an agent follow the same rules. You can also run the tests without an agent.

For example, imagine you have two logins named “Bank”. A new app should let you tell them apart. If it quietly picks the first one when you change a password, it can overwrite the wrong account. We include that case so every builder can check it.

Try the [sample vault](https://github.com/defensestation/ds-vault/blob/main/docs/tutorials/core-reader.md). The first read shows six items. A seventh appears when you supply the extra locker secret. Take away one piece of an attachment and the list can still look complete, even though recovery must stop. Our tests check both situations.

Our own programs passed 862 format checks. Lean checked 461 mathematical statements about the rules. The next milestone is for independent teams to open, edit and recover the same vault. We invite builders and reviewers to try it with synthetic data.

**Could you leave tomorrow and take your vault with you?** That’s the question worth asking of any vault, including ours.

*Read the [technical paper](https://github.com/defensestation/ds-vault/blob/main/docs/DS-Vault-technical.md), [terms of use](https://github.com/defensestation/ds-vault/blob/main/COMMERCIAL.md) or [private security reporting guide](https://github.com/defensestation/ds-vault/blob/main/SECURITY.md).*
