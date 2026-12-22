---
name: stellar-post-quantum
description: Post-quantum (quantum-resistant) signatures on Stellar. Entry point with the Quantum Preparedness Plan status (what works for C contract accounts today, what waits for G classic accounts), the CAP-87 ML-DSA host functions, and the pitfalls that make an ML-DSA signer bypassable, routing to contract-accounts.md (ML-DSA signers on OpenZeppelin smart accounts and in a custom __check_auth, tests, upgrading a deployed account, Crossmint, Nido, Manatee) and client-signing.md (key generation, signing auth entries, re-simulation, key custody, context strings). Use when making a Stellar wallet, smart account, exchange, custodian or issuer quantum-safe, adding ML-DSA (FIPS 204, Dilithium) signers, calling ml_dsa_65_verify or verify_sig_ml_dsa_*, or asking whether Stellar or G addresses are quantum safe, about Protocol 30 (CAP-87), or about the Stage 2 upgrade for classic accounts.
user-invocable: true
argument-hint: "[post-quantum task]"
---

# Post-Quantum Signatures on Stellar

Stellar accounts sign with Ed25519. Nobody has broken Ed25519, and no quantum computer that exists today can. A large enough one could, though: Shor's algorithm derives an Ed25519 private key from its public key. A `G...` address *is* an Ed25519 public key, so every classic account is exposed from the day it is created, not only after its first transaction (unlike chains whose addresses are hashes of keys). The Stellar Development Foundation's Quantum Preparedness Plan moves the network to post-quantum signatures in stages. This file routes; the deep dives live alongside it.

> **Last verified against Protocol 30** (Mainnet since November 23, 2026, ledger 65,633,432), `soroban-sdk` 30.1.0, Stellar CLI 30.1.0, `@stellar/stellar-sdk` 17.5.0, `@noble/post-quantum` 0.8.0, and SDF's [Quantum readiness on Stellar](https://stellar.org/quantum-readiness) page as of December 2026. Stage 2 and Stage 3 dates are plans and they move. Check that page before you quote a date to anyone.

## Where things stand

| Stage | What it gives | Status |
|---|---|---|
| Stage 1 | ML-DSA-44, ML-DSA-65 and ML-DSA-87 verification inside contracts ([CAP-87](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md)), so a `C...` contract account can require a post-quantum signature | **Live** on Mainnet since Protocol 30 |
| Stage 2 | Post-quantum signers on `G...` classic accounts, added with `set_options`. Same address, balance and history. Hybrid signing (require ML-DSA *and* Ed25519) is planned alongside it | **Planned for Q1 2027.** No CAP yet; the design is in open discussions (see [below](#classic-g-accounts-planning-for-stage-2)) |
| Stage 3 | Readiness to retire Ed25519 for new transaction authorization, with a recovery path for accounts that never added a post-quantum signer | **Ready by Q2 2027.** Retirement happens only if needed, decided with the community |

Validators sign consensus (SCP) messages with Ed25519 too. That moves through a separate, coordinated upgrade with no date yet.

## What works today: `C...` versus `G...`

The answer depends on the kind of account, not the kind of business.

| If the user builds or runs... | Post-quantum today? | What to tell them |
|---|---|---|
| Contract account wallets (`C...`): smart, passkey and embedded wallets, OpenZeppelin smart accounts, Crossmint wallets | **Yes** | Add an ML-DSA signer and require it. Route to the companion file below. |
| Contracts that authorize users with `require_auth` (DeFi protocols, SEP-41 tokens) | **Already compatible**, in most cases | `require_auth` hands the check to the account's own `__check_auth`, so ML-DSA accounts work unchanged. Review only contracts that verify signatures themselves (`ed25519_verify`, `secp256r1_verify`) or assume every user has a `G...` address. |
| `G...` accounts: exchanges, custodians, anchors, asset issuers, Varial and other classic wallets | **No** | No post-quantum signer type exists for `set_options` yet. Either wait for Stage 2 (same address) or move funds to a contract account now (a *new* `C...` address, so balances move and every integration that stores the old address must change, and some integrations don't support `C...` addresses yet). |
| Relayers and fee payers | Not for their own account | Nothing changes for them. Their Ed25519 signature pays the fee but can't authorize anything on an ML-DSA account. |
| Validators | No | Wait for the consensus upgrade. |

## Read the file that matches the task

| The user wants to | Read |
|---|---|
| Write their own account contract that verifies ML-DSA in `__check_auth`, test it, deploy it, or add ML-DSA to an already deployed custom account by upgrading it in place (Crossmint's v3 upgrade is the worked example) | [contract-accounts.md, Custom accounts](contract-accounts.md#custom-accounts) |
| Add an ML-DSA signer to an OpenZeppelin smart account (Smart Account Kit wallets included), pick or write a verifier contract, or compare Nido, Manatee and other ML-DSA wallets | [contract-accounts.md, OpenZeppelin smart accounts](contract-accounts.md#openzeppelin-smart-accounts) |
| Generate ML-DSA keys, sign a Soroban authorization entry from a client, fix a transaction that fails only after signing, plan key custody and recovery, or choose a context string | [client-signing.md](client-signing.md) |

## The CAP-87 host functions

One host function per ML-DSA parameter set. Each takes a public key, a message, a signature and a context.

| Parameter set | Host function | `soroban-sdk` call | NIST category | Public key | Signature |
|---|---|---|---|---|---|
| ML-DSA-44 | `verify_sig_ml_dsa_44` | `env.crypto().ml_dsa_44_verify()` | 2 | 1312 bytes | 2420 bytes |
| ML-DSA-65 | `verify_sig_ml_dsa_65` | `env.crypto().ml_dsa_65_verify()` | 3 | 1952 bytes | 3309 bytes |
| ML-DSA-87 | `verify_sig_ml_dsa_87` | `env.crypto().ml_dsa_87_verify()` | 5 | 2592 bytes | 4627 bytes |

```rust
// soroban-sdk 30.0.0
env.crypto().ml_dsa_65_verify(
    &public_key, // &BytesN<1952>
    &message,    // &Bytes: in __check_auth, the 32-byte signature_payload
    &signature,  // &BytesN<3309>
    &context,    // &Bytes: 0 to 255 bytes, the same bytes the signer used
);
```

What the host does, and why it matters:

- **Pure ML-DSA, external interface.** The host implements FIPS 204 `ML-DSA.Verify`, not the pre-hashed HashML-DSA variant, and it takes the full message, not a digest. A signer that produced HashML-DSA signatures, or that formatted the message itself with the internal interface, won't verify.
- **The context is part of the signature.** FIPS 204 binds a 0 to 255 byte context string into every signature. The signer and the contract must pass exactly the same bytes. Empty is the default for most libraries.
- **It traps; it doesn't return `false`.** A bad signature, a wrong key or signature length, a malformed encoding, or a context over 255 bytes all trap with `Error(Crypto, InvalidInput)`. The contract can't catch it, so the authorization fails. That is the behavior you want in `__check_auth`. Expect two different error codes: unit tests that call `try_invoke_contract_check_auth` see `Error(Crypto, InvalidInput)`, while simulation and the network report the failed `require_auth` as `Error(Auth, InvalidAction)`.
- **Parameter sets never cross-verify.** A key from one set can't check a signature from another. Switching sets means adding a new key, not converting the old one.
- **Requirements.** Protocol 30, `soroban-sdk` 30.0.0 or later, and Stellar CLI 30 or later to build. Contracts that import these functions fail to link on earlier protocols.

Which parameter set: SDF engineers recommend **at least ML-DSA-65**, with the option to move to ML-DSA-87, and an account design that lets the level change later (a separate signer type per parameter set instead of a hard-coded key length). ML-DSA-87 costs the most in bytes and CPU; ML-DSA-44 is the smallest at a lower security level. For scale, Crossmint measured `__check_auth` at about 0.84 M CPU instructions with Ed25519, 2.74 M with ML-DSA-65 and 4.37 M with ML-DSA-87. Measure your own account by simulating.

## What an ML-DSA signer protects, and what it doesn't

- **It protects** what the contract account authorizes through `__check_auth`: moving funds, changing signers, upgrading its code, and anything else its rules require a signature for.
- **It doesn't change the transaction envelope.** Every transaction still has a source account and a fee payer (a fee-bump too), and both are `G...` addresses that sign with Ed25519. They can't authorize anything on the contract account unless it lists them as signers, but their own balances stay only as safe as Ed25519 until Stage 2. Say this plainly when someone asks whether their setup is "fully quantum-safe".
- **A passkey doesn't become post-quantum.** WebAuthn passkeys sign with P-256 (secp256r1), which a quantum attacker breaks just like Ed25519. Wallets add ML-DSA as a *separate* signer next to the passkey or Ed25519 key, and the account's rules decide when each is required.

## Pitfalls shared by every setup

1. **"Either key" rules protect nothing.** If the account accepts the passkey *or* the ML-DSA signature for the same action, an attacker forges the passkey and ignores ML-DSA. Require both (hybrid), or require ML-DSA for that action. Close every path: old rules, admin and upgrade rules, and the recovery path. A recovery flow that lets the passkey alone replace the ML-DSA key is a bypass.
2. **Context mismatch fails every signature.** There is no Stellar-wide standard context yet, and live contracts differ: empty (the ML-DSA Account example and Crossmint), `manatee-wallet/v1`, `nido-mldsa-v1` and `stellar-pq-account:v1`. Pick one, write it down next to the key and signature formats, and make wallets match it byte for byte. [Discussion #2091](https://github.com/orgs/stellar/discussions/2091) also found `steq/v1` on a Mainnet contract and proposes a standard.
3. **Simulate again after signing.** The first simulation records authorization but doesn't run `__check_auth`, so its resource numbers leave out the ML-DSA verification. Submitting with them fails with `INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED` even though the signature is valid, and the fee is still charged. Re-simulate with the signed entries and submit with those resources. On testnet, one XLM transfer out of an ML-DSA-65 account reserved 0.54 M CPU instructions in the first simulation and 3.44 M in the second. See [client-signing.md](client-signing.md#sign-an-authorization-entry-in-javascript).
4. **Bytes cost money.** Keys are 1312 to 2592 bytes and signatures 2420 to 4627 bytes. Storing full keys costs rent (Crossmint: about 0.36 XLM to add an ML-DSA-65 signer versus about 0.042 XLM for Ed25519). Storing only a hash of the key keeps storage small, but then every signature carries the full key, about 5 KB per ML-DSA-65 authorization. A signer-added event that carries the full key also runs into the 16,384-byte per-transaction event limit, which caps how many keys one transaction can add.
5. **Add, test, then tighten, in separate transactions.** Add the ML-DSA signer, prove it works with a small action, and only then remove the old paths. Never remove an old signer in the same transaction that adds the new one, and never remove the last rule or signer that can manage the account: a wrong client signature or a lost key then locks the account for good.
6. **Don't invent APIs.** As of Protocol 30 there is no ML-DSA signer type for classic accounts, no ML-DSA key generation in the Stellar SDKs or CLI, no SEP-23 strkey for ML-DSA keys, and no ML-DSA verifier shipped by OpenZeppelin. Proposals and draft branches exist; none of them is usable on the network.
7. **Estimate cost on the target network.** Rent on Mainnet is much higher than on testnet, so a testnet deploy or signer-add cost says little about Mainnet. Simulate on the network you'll use.
8. **Pairing-based ZK isn't post-quantum.** Groth16 over BN254 or BLS12-381 breaks under Shor's algorithm the same way Ed25519 does, and the plan doesn't cover ZK proof systems yet. See `../stellar-zk-proofs/SKILL.md` for what those verifiers are, and don't present them as quantum-safe.

## Classic `G...` accounts: planning for Stage 2

What SDF has published about Stage 2:

- A Core Advancement Proposal will add post-quantum signer types for classic accounts. An account adds one with `set_options` next to its Ed25519 key, weights it, and later sets the old key's weight to zero. No new account, no address change, no balance migration. The account ID stays an Ed25519 key shown as `G...`.
- Hybrid signing is planned, so an account can require both an ML-DSA and an Ed25519 signature. SDF also stays open to other schemes, such as hash-based SLH-DSA.
- Wallets, SDKs, anchors and SEPs will need updates for key generation, signing and verification.

The design is still open. These discussions shape it, so read them instead of guessing at formats:

| Discussion | Topic |
|---|---|
| [#2057](https://github.com/orgs/stellar/discussions/2057) | A new signature format: scheme, key identifier (the hash of the public key), and a scope bitmap saying which source accounts a signature counts for. The 4-byte hint is cheap to grind, which is fine for Ed25519 but not for kilobyte-sized post-quantum signatures. |
| [#2083](https://github.com/orgs/stellar/discussions/2083) | Strkeys for post-quantum signers. An ML-DSA-65 key as a `G...` strkey is about 3,128 characters, and a 32-byte ML-DSA seed would look like an Ed25519 `S...` seed. |
| [#2088](https://github.com/orgs/stellar/discussions/2088), [#2089](https://github.com/orgs/stellar/discussions/2089) | Recovering accounts that never migrated before Stage 3: a zero-knowledge proof of the seed, or commit-and-reveal of the seed. |
| [#2084](https://github.com/orgs/stellar/discussions/2084) | Post-quantum signing for validators. |

What a `G...` account holder can do now: list every place that signs with Ed25519 (hot wallets, issuers, multisig setups, signing services), keep signer and threshold configurations documented so a signer swap is a routine change, follow [stellar.org/quantum-readiness](https://stellar.org/quantum-readiness) for the Stage 2 date, and move to a contract account only if they need protection before then and can handle the new address.

## When to use this skill

- Adding an ML-DSA signer to a smart wallet, passkey wallet, treasury or custody contract on Stellar
- Writing or reviewing a contract that calls `ml_dsa_44_verify`, `ml_dsa_65_verify` or `ml_dsa_87_verify`
- Answering whether Stellar, a `G...` address, or a specific wallet is quantum-safe, and what to do about it
- Planning an exchange, custodian, anchor or issuer migration for Stage 2
- Debugging an ML-DSA authorization that fails on the network but passes locally

## Related skills

- `__check_auth`, storage, upgrades, contract testing → `../stellar-smart-contracts/SKILL.md`
- Smart Account Kit, passkeys, relayers, frontend signing → `../stellar-dapp/SKILL.md` and `../stellar-dapp/smart-accounts.md`
- CAPs and SEPs referenced here → `../stellar-standards/SKILL.md`
- ZK verifiers and the pairing curves they use → `../stellar-zk-proofs/SKILL.md`
- Issuer accounts, signers and thresholds → `../stellar-assets/SKILL.md`

## Sources

- [Quantum Readiness](https://developers.stellar.org/docs/build/quantum-readiness) section of the Stellar docs, including [Choosing an ML-DSA Setup](https://developers.stellar.org/docs/build/quantum-readiness/choosing-a-setup), [Adding ML-DSA to an Existing Account](https://developers.stellar.org/docs/build/quantum-readiness/upgrade-existing-accounts) and [Post-Quantum Projects on Stellar](https://developers.stellar.org/docs/build/quantum-readiness/ecosystem)
- [ML-DSA and post-quantum signatures](https://developers.stellar.org/docs/learn/fundamentals/contract-development/authorization#ml-dsa) and the [ML-DSA Account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/ml-dsa-account)
- [CAP-87](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0087.md) and [FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf)
- SDF: [Quantum readiness on Stellar](https://stellar.org/quantum-readiness), [Introducing the Quantum Preparedness Plan](https://stellar.org/blog/foundation-news/introducing-the-quantum-preparedness-plan), [Stellar's Quantum Preparedness Update](https://stellar.org/blog/foundation-news/stellars-quantum-preparedness-update)
