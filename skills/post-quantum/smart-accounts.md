# ML-DSA Signers on OpenZeppelin Smart Accounts

Adding a post-quantum signer to an [OpenZeppelin smart account](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts) (`stellar-accounts`, the account [Smart Account Kit](https://github.com/stellar/smart-account-kit) deploys) without changing the account's code or its `C...` address, plus the wallets that already ship ML-DSA. Companion to [SKILL.md](SKILL.md). For a custom account with its own `__check_auth`, read [contract-accounts.md](contract-accounts.md).

Everything here assumes `stellar-accounts` **v0.8.0 or later**. Earlier versions sign a different digest and have no `auth_digest`.

## How this differs from a custom account

Both are `C...` contract accounts, and in both the transaction envelope still signs with Ed25519. What changes is where ML-DSA plugs in:

| | OpenZeppelin smart account (this file) | Custom account ([contract-accounts.md](contract-accounts.md)) |
|---|---|---|
| Account code | Unchanged. ML-DSA arrives as a new signer. | You write `__check_auth`, or upgrade it in place. |
| Who calls `ml_dsa_*_verify` | A separate verifier contract | The account itself |
| What the ML-DSA key signs | The auth digest: `sha256` of the `AuthDigestPreimage` XDR | The host's 32-byte `signature_payload` |
| What the account stores | `sha256(public_key)` as `key_data` (256-byte cap). The full key travels with each signature. | Your choice: the full key, or a hash with the key in each signature |
| When ML-DSA is required | Context rules and policies | Your own account logic |
| Signature in the auth entry | An `AuthPayload`: the signer map plus `context_rule_ids` | Whatever your `Signature` type decodes |
| Examples | Manatee Wallet, the ML-DSA smart account demo | The `ml_dsa_account` example, Crossmint |

If the wallet was created with Smart Account Kit, it is an OpenZeppelin smart account: stay in this file.

## How the account holds an ML-DSA key

OpenZeppelin smart accounts hand signature checks to **verifier contracts**. A signer is the pair `Signer::External(verifier_address, key_data)`. Signers are grouped into **context rules**, and each rule decides which signers and policies an action needs. Adding ML-DSA means adding an `External` signer that points to an ML-DSA verifier. The account's code doesn't change.

Two facts from the v0.8.0 source shape every ML-DSA design:

- **`key_data` is capped at 256 bytes** (`MAX_EXTERNAL_KEY_SIZE`; larger fails with `KeyDataTooLarge`, error 3013). An ML-DSA public key is 1312 to 2592 bytes, so it can't be the key data. Verifiers store the **SHA-256 hash of the public key** as `key_data`, and every signature carries the full public key next to the signature. The verifier hashes the key it receives, compares it with `key_data`, and then verifies. Storage per signer stays small; every ML-DSA-65 authorization grows by about 5 KB.
- **`External` signers don't sign the host's `signature_payload`.** They sign `sha256(AuthDigestPreimage.to_xdr())`, where the preimage holds the account address, the `signature_payload`, and the context rule IDs the client chose. The account's `auth_digest` view returns the same 32 bytes, so simulate it to check a client's math.

A verifier implements the `Verifier` trait (`verify`, `canonicalize_key` and `batch_canonicalize_key` in v0.8.0). It should be stateless and not upgradable, so its behavior can't change under the accounts that depend on it.

## Pick a verifier

**OpenZeppelin doesn't ship an ML-DSA verifier.** A feature request is open ([OpenZeppelin/stellar-contracts#1014](https://github.com/OpenZeppelin/stellar-contracts/issues/1014)). Use a community verifier, or write one against the `Verifier` trait of the `stellar-accounts` version you build with. The community verifiers below are, as far as the Stellar docs know, unaudited: check each one's audit status and read its code before it guards real value.

| Verifier | Parameter sets | Signature data | Context | Status |
|---|---|---|---|---|
| [Manatee Wallet](https://github.com/lightsail-network/manatee-wallet/tree/main/contracts/mldsa-verifier) | ML-DSA-44, 65 and 87, picked by the length of the signature data | public key followed by signature | `manatee-wallet/v1` (the empty context is rejected) | MIT, deployed on Mainnet and testnet; addresses in section 12 of its [`spec/formats.md`](https://github.com/lightsail-network/manatee-wallet/blob/main/spec/formats.md#12-contracts-on-the-network) |
| [Perch `perch-mldsa-verifier`](https://github.com/stellar-registry/perch/tree/main/crates/perch-mldsa-verifier) | ML-DSA-65 | XDR of the map `{ public_key, signature }` (`MlDsaSigData`) | `nido-mldsa-v1` | Apache-2.0, version 0.2.0, published in Perch's `perch/verifiers` registry; used by Nido |
| [ML-DSA smart account demo](https://github.com/brunomlr/mldsa-smart-account-demo/tree/main/contracts/mldsa-verifier) | ML-DSA-65 | XDR of `{ public_key, signature }` | `nido-mldsa-v1` | Testnet demo with no license: learn from it, don't deploy it |

Perch and the demo take exactly the 32-byte `sha256(public_key)` as `key_data`. Manatee's verifier reads the first 32 bytes of `key_data` as that hash: Manatee Wallet appends layout bytes after it (version, parameter set, role), and the verifier also accepts the bare 32-byte hash. Perch and the demo share one format and context, so a signature made for one verifies on the other. Manatee's format and context differ: a signature made for it doesn't verify on the other two, even with the same key. Verifiers trap on a signature that doesn't verify instead of returning `false`, like the host function they call. Every account that uses a verifier points to the same contract address, so deploy your own or reuse a deployment you have reviewed.

## Add the signer to an existing account

1. **Deploy the verifier, or choose an existing deployment.**
2. **Generate the user's ML-DSA key on the client** and protect the seed ([client-signing.md](client-signing.md#key-custody-and-recovery)).
3. **Add a context rule that requires both signers.** Call `add_context_rule` with the existing passkey or Ed25519 signer *and* the new `External` ML-DSA signer, authorized by the account's current signers. A rule with no policies needs every signer in it, so this rule requires both. While testing, scope the rule to one contract or give it an expiration.
4. **Test it.** Send a small action through the new rule. It must succeed with the right ML-DSA key and fail with a wrong key or a changed signature byte.
5. **Close the bypasses, in a separate transaction.** The client picks which rule each action uses, so any rule that still matches without ML-DSA is a way around it. Remove the old passkey-only rules with `remove_context_rule`. (`remove_signer` can't empty a rule: a rule must keep at least one signer or policy, or it fails with `NoSignersAndPolicies`.)

Two traps that lock accounts or silently weaken them:

- **Don't remove the last rule that can manage the account.** Adding, changing and removing rules, signers and policies is authorized by the account itself, through a `Default` rule or a `CallContract` rule for the account's own address. The library doesn't stop you from removing the last one, or from letting it expire. Before removing an old rule, make sure a non-expiring rule like that includes the ML-DSA signer. Otherwise nothing can ever change the account again.
- **Threshold policies don't follow new signers.** Adding a signer to a rule with no policies makes it required at once. Adding it to a rule with a threshold policy doesn't raise the threshold: a 2-of-2 rule quietly becomes 2-of-3, and the ML-DSA signature isn't required at all. Update the threshold in the same transaction as the signer.

The [ML-DSA smart account demo](https://github.com/brunomlr/mldsa-smart-account-demo) runs this flow on testnet against an unmodified OpenZeppelin smart account (`v0.9.0-rc.1`), including a hybrid rule and adding a signer to an existing account.

## Signing from a client

An OpenZeppelin smart account is authorized like any custom account: simulate, replace the account entry's signature, simulate again in enforcing mode, submit (the same four steps as [client-signing.md](client-signing.md#sign-an-authorization-entry-in-javascript)). The difference is what goes in the entry:

- Every `External` signer signs the **auth digest** (`sha256` of the `AuthDigestPreimage` XDR), not the raw `signature_payload` the SDK hands the callback.
- The entry's signature is an **`AuthPayload`**: the map of signers to signature data, plus `context_rule_ids`, one rule ID per authorization context.
- The ML-DSA signature data has whatever shape the chosen verifier decodes (see the table above), signed with that verifier's context.

[Smart Account Kit](https://github.com/stellar/smart-account-kit) implements this flow for passkey, Ed25519 and policy signers, but it doesn't create ML-DSA keys or signatures. For ML-DSA, add the signature data yourself or use a wallet that already does. The OpenZeppelin [`auth_entries` test module](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts/src/smart_account/test) and the [accounts README](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts#authorizing-from-a-client) are the reference for building the entry.

## Wallets and frameworks that already use ML-DSA

Most of these are community projects, some in beta or demo stage. Listing one isn't an endorsement.

- **Crossmint** ([stellar-smart-account](https://github.com/crossmint/stellar-smart-account)): its own smart account contract, not OpenZeppelin's. v3.0.0 (released December 14, 2026) adds ML-DSA-65 and ML-DSA-87 signer types with an empty context; v2 accounts upgrade in place. See [contract-accounts.md](contract-accounts.md#worked-example-crossmint-v2-to-v3).
- **Nido** ([nido.fyi](https://nido.fyi), [source](https://github.com/nidohq/nido)): a passkey wallet on the [Perch](https://github.com/stellar-registry/perch) smart account framework. New accounts get a hybrid signer by default: every rule requires both the passkey's P-256 signature and an ML-DSA-65 signature. The ML-DSA key is derived from the passkey's WebAuthn PRF output, so nothing is stored and one passkey prompt makes both signatures; recovery through trusted friends replaces both keys; where the passkey has no PRF, the account falls back to the passkey alone. Live on testnet, with Mainnet planned. Not externally audited yet.
- **Manatee Wallet** ([source](https://github.com/lightsail-network/manatee-wallet)): a passkey-only smart account wallet with no extension and no backend, in beta, with contracts on Mainnet and testnet and no outside audit yet. It uses ML-DSA three ways: native ML-DSA passkeys where the password manager supports them, an ML-DSA-87 signer next to a P-256 passkey where it doesn't, and a 24-word ML-DSA-87 recovery code that works with an open-source recovery tool. Its native ML-DSA passkeys sign WebAuthn data through a separate verifier, not the raw payload.
- **Partners SDF lists** on [stellar.org/quantum-readiness](https://stellar.org/quantum-readiness) as supporting post-quantum signatures on Stellar: Crossmint, Utila and Volta Circuit. The [Ecosystem Directory](https://stellar.org/ecosystem) tags more under "Quantum Signature".
