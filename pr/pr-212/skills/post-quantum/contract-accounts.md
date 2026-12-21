# ML-DSA Signers on Contract Accounts

Adding a post-quantum signer to a contract account (`C...`), an account implemented as a smart contract. ML-DSA plugs into two kinds of contract account in different places: an [OpenZeppelin smart account](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts) (`stellar-accounts`, the account [Smart Account Kit](https://github.com/stellar/smart-account-kit) deploys) takes it as a new signer without new account code, and a custom account verifies it in its own `__check_auth`. This file covers both, and the wallets that already ship ML-DSA. Companion to [SKILL.md](SKILL.md).

- [How the two kinds differ](#how-the-two-kinds-differ)
- [OpenZeppelin smart accounts](#openzeppelin-smart-accounts): how the account holds the key, verifiers, adding the signer, client signing
- [Custom accounts](#custom-accounts): the minimal ML-DSA account, tests, deploy, real-account design, upgrading a deployed account
- [Wallets and frameworks that already use ML-DSA](#wallets-and-frameworks-that-already-use-ml-dsa)

## How the two kinds differ

Both are `C...` contract accounts, and in both the transaction envelope still signs with Ed25519. What changes is where ML-DSA plugs in:

| | [OpenZeppelin smart account](#openzeppelin-smart-accounts) | [Custom account](#custom-accounts) |
|---|---|---|
| Account code | Unchanged. ML-DSA arrives as a new signer. | You write `__check_auth`, or upgrade it in place. |
| Who calls `ml_dsa_*_verify` | A separate verifier contract | The account itself |
| What the ML-DSA key signs | The auth digest: `sha256` of the `AuthDigestPreimage` XDR | The host's 32-byte `signature_payload` |
| What the account stores | `sha256(public_key)` as `key_data` (256-byte cap). The full key travels with each signature. | Your choice: the full key, or a hash with the key in each signature |
| When ML-DSA is required | Context rules and policies | Your own account logic |
| Signature in the auth entry | An `AuthPayload`: the signer map plus `context_rule_ids` | Whatever your `Signature` type decodes |
| Examples | Manatee Wallet, the ML-DSA smart account demo | The `ml_dsa_account` example, Crossmint |

If the wallet was created with Smart Account Kit, it is an OpenZeppelin smart account.

[Perch](https://github.com/stellar-registry/perch), the account behind Nido, sits in between. It is its own account code, but its signer, `AuthPayload` and verifier types match OpenZeppelin's, so ML-DSA also plugs in through a verifier contract. Two things differ. Its signers sign another digest (`addr_oz_v1`: `sha256(sha256(domain || account || signature_payload) || context_rule_ids XDR)`), so a client built for OpenZeppelin v0.8.0 can't sign for it. Its rules change only through `apply_doc`, not `add_context_rule`. Use Perch's own client, `perch-js`, for Perch accounts.

## OpenZeppelin smart accounts

Everything in this part assumes `stellar-accounts` **v0.8.0 or later**. Earlier versions sign a different digest and have no `auth_digest` view.

### How the account holds an ML-DSA key

OpenZeppelin smart accounts hand signature checks to **verifier contracts**. A signer is the pair `Signer::External(verifier_address, key_data)`. Signers are grouped into **context rules**, and each rule decides which signers and policies an action needs. Adding ML-DSA means adding an `External` signer that points to an ML-DSA verifier. The account's code doesn't change.

Two facts from the v0.8.0 source shape every ML-DSA design:

- **`key_data` is capped at 256 bytes** (`MAX_EXTERNAL_KEY_SIZE`; larger fails with `KeyDataTooLarge`, error 3013). An ML-DSA public key is 1312 to 2592 bytes, so it can't be the key data. Verifiers store the **SHA-256 hash of the public key** as `key_data`, and every signature carries the full public key next to the signature. The verifier hashes the key it receives, compares it with `key_data`, and then verifies. Storage per signer stays small; every ML-DSA-65 authorization grows by about 5 KB.
- **`External` signers don't sign the host's `signature_payload`.** They sign `sha256(AuthDigestPreimage.to_xdr())`, where the preimage holds the account address, the `signature_payload`, and the context rule IDs the client chose. The account's `auth_digest` view returns the same 32 bytes, so simulate it to check a client's math.

A verifier implements the `Verifier` trait (`verify`, `canonicalize_key` and `batch_canonicalize_key` in v0.8.0). It should be stateless and not upgradable, so its behavior can't change under the accounts that depend on it.

### Pick a verifier

**OpenZeppelin doesn't ship an ML-DSA verifier.** A feature request is open ([OpenZeppelin/stellar-contracts#1014](https://github.com/OpenZeppelin/stellar-contracts/issues/1014)). Use a community verifier, or write your own. The released `stellar-accounts` crate (v0.8.0) builds on `soroban-sdk` 28 and `ml_dsa_65_verify` needs 30, so the community verifiers don't link it: each is a standalone contract on `soroban-sdk` 30 that exports the trait's three functions with the same names and argument order. Do the same. The community verifiers below are, as far as the Stellar docs know, unaudited: check each one's audit status and read its code before it guards real value.

| Verifier | Parameter sets | Signature data | Context | Status |
|---|---|---|---|---|
| [Manatee Wallet](https://github.com/lightsail-network/manatee-wallet/tree/main/contracts/mldsa-verifier) | ML-DSA-44, 65 and 87, picked by the length of the signature data | public key followed by signature | `manatee-wallet/v1` (the empty context is rejected) | MIT, deployed on Mainnet and testnet; addresses in section 12 of its [`spec/formats.md`](https://github.com/lightsail-network/manatee-wallet/blob/main/spec/formats.md#12-contracts-on-the-network) |
| [Perch `perch-mldsa-verifier`](https://github.com/stellar-registry/perch/tree/main/crates/perch-mldsa-verifier) | ML-DSA-65 | XDR of the map `{ public_key, signature }` (`MlDsaSigData`) | `nido-mldsa-v1` | Apache-2.0, version 0.2.0, published in Perch's `perch/verifiers` registry; used by Nido |
| [ML-DSA smart account demo](https://github.com/brunomlr/mldsa-smart-account-demo/tree/main/contracts/mldsa-verifier) | ML-DSA-65 | XDR of `{ public_key, signature }` | `nido-mldsa-v1` | Testnet demo with no license: learn from it, don't deploy it |

Perch and the demo take exactly the 32-byte `sha256(public_key)` as `key_data`. Manatee's verifier reads the first 32 bytes of `key_data` as that hash: Manatee Wallet appends layout bytes after it (version, parameter set, role), and the verifier also accepts the bare 32-byte hash. Perch and the demo share one format and context, so a signature made for one verifies on the other. Manatee's format and context differ: a signature made for it doesn't verify on the other two, even with the same key. Verifiers trap on a signature that doesn't verify instead of returning `false`, like the host function they call. Every account that uses a verifier points to the same contract address, so deploy your own or reuse a deployment you have reviewed.

### Add the signer to an existing account

1. **Deploy the verifier, or choose an existing deployment.**
2. **Generate the user's ML-DSA key on the client** and protect the seed ([client-signing.md](client-signing.md#key-custody-and-recovery)).
3. **Add a context rule that requires both signers.** Call `add_context_rule` with the existing passkey or Ed25519 signer *and* the new `External` ML-DSA signer, authorized by the account's current signers. A rule with no policies needs every signer in it, so this rule requires both. While testing, scope the rule to one contract or give it an expiration.
4. **Test it.** Send a small action through the new rule. It must succeed with the right ML-DSA key and fail with a wrong key or a changed signature byte.
5. **Close the bypasses, in a separate transaction.** The client picks which rule each action uses, so any rule that still matches without ML-DSA is a way around it. Remove the old passkey-only rules with `remove_context_rule`. (`remove_signer` can't empty a rule: a rule must keep at least one signer or policy, or it fails with `NoSignersAndPolicies`.)

Two traps that lock accounts or silently weaken them:

- **Don't remove the last rule that can manage the account.** Adding, changing and removing rules, signers and policies is authorized by the account itself, through a `Default` rule or a `CallContract` rule for the account's own address. The library doesn't stop you from removing the last one, or from letting it expire. Before removing an old rule, make sure a non-expiring rule like that includes the ML-DSA signer. Otherwise nothing can ever change the account again.
- **Threshold policies don't follow new signers.** Adding a signer to a rule with no policies makes it required at once. Adding it to a rule with a threshold policy doesn't raise the threshold: a 2-of-2 rule quietly becomes 2-of-3, and the ML-DSA signature isn't required at all. Raise the threshold right after you add the signer. That is a second transaction, because the threshold lives in the policy contract, and the rule doesn't require ML-DSA until it lands.

The [ML-DSA smart account demo](https://github.com/brunomlr/mldsa-smart-account-demo) runs this flow on testnet against an unmodified OpenZeppelin smart account (`v0.9.0-rc.1`), including a hybrid rule and adding a signer to an existing account.

### Signing from a client

An OpenZeppelin smart account is authorized like any custom account: simulate, replace the account entry's signature, simulate again in enforcing mode, submit (the same four steps as [client-signing.md](client-signing.md#sign-an-authorization-entry-in-javascript)). The difference is what goes in the entry:

- Every `External` signer signs the **auth digest** (`sha256` of the `AuthDigestPreimage` XDR), not the raw `signature_payload` the SDK hands the callback.
- The entry's signature is an **`AuthPayload`**: the map of signers to signature data, plus `context_rule_ids`, one rule ID per authorization context.
- The ML-DSA signature data has whatever shape the chosen verifier decodes (see the table above), signed with that verifier's context.

[Smart Account Kit](https://github.com/stellar/smart-account-kit) implements this flow for passkey, Ed25519 and policy signers, but it doesn't create ML-DSA keys or signatures. For ML-DSA, add the signature data yourself or use a wallet that already does. The kit's `signAuthEntryWithSigners` helper accepts a custom `AuthDigestSigner`, so one that signs the digest with ML-DSA covers ordinary calls; the helper refuses changes to the account itself (signers, rules, policies, `upgrade`). The OpenZeppelin [`auth_entries` test module](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts/src/smart_account/test) and the [accounts README](https://github.com/OpenZeppelin/stellar-contracts/tree/v0.8.0/packages/accounts#authorizing-from-a-client) are the reference for building the entry.

## Custom accounts

Your own account contract that verifies an ML-DSA signature in `__check_auth`, and how an account that is already deployed gets ML-DSA without changing its address.

> Implementing a contract account needs a very good understanding of Soroban authorization, plus rigorous testing and review. The code below is the official minimal example: one key, no rotation, no recovery, no policy. Use it as an API reference, not as a wallet.

### Toolchain

- Protocol 30 on the target network (testnet and Mainnet both run it).
- `soroban-sdk` 30.0.0 or later. Moving from an earlier SDK can bring breaking changes of its own, so upgrade the SDK as a separate step and make sure the existing tests still pass first.
- Stellar CLI 30 or later to build with SDK 30.
- A Rust ML-DSA crate as a **dev-dependency only**, for signing in tests. The contract itself only verifies, through the host.

```toml
[dependencies]
soroban-sdk = { version = "30.0.0" }

[dev-dependencies]
soroban-sdk = { version = "30.0.0", features = ["testutils"] }
ml-dsa = { version = "0.1.2", default-features = false, features = ["alloc"] }
```

### The minimal account: one ML-DSA-65 key

This is [`ml_dsa_account`](https://github.com/stellar/soroban-examples/tree/main/ml_dsa_account) from soroban-examples, the [Simple Account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/simple-account) with Ed25519 swapped for ML-DSA-65.

```rust
#![no_std]

#[contract]
struct MlDsaAccount;

use soroban_sdk::{
    auth::{Context, CustomAccountInterface},
    contract, contractimpl, contracttype,
    crypto::Hash,
    Bytes, BytesN, Env, Error, Vec,
};

// Size in bytes of an encoded ML-DSA-65 public key (FIPS 204).
pub const PUBLIC_KEY_LEN: usize = 1952;
// Size in bytes of an encoded ML-DSA-65 signature (FIPS 204).
pub const SIGNATURE_LEN: usize = 3309;

// FIPS 204 context string the owner signs with. A signature made under one
// context does not verify under another. Empty is the default most signers use.
pub const CONTEXT: &[u8] = b"";

#[derive(Clone)]
#[contracttype]
pub enum DataKey {
    Owner,
}

#[contractimpl]
impl MlDsaAccount {
    // Initialize the contract with the ML-DSA-65 public key as the owner.
    pub fn __constructor(env: Env, public_key: BytesN<PUBLIC_KEY_LEN>) {
        env.storage().instance().set(&DataKey::Owner, &public_key);
    }
}

#[contractimpl]
impl CustomAccountInterface for MlDsaAccount {
    type Signature = BytesN<SIGNATURE_LEN>;
    type Error = Error;

    #[allow(non_snake_case)]
    fn __check_auth(
        env: Env,
        signature_payload: Hash<32>,
        signature: Self::Signature,
        _auth_contexts: Vec<Context>,
    ) -> Result<(), Self::Error> {
        let public_key: BytesN<PUBLIC_KEY_LEN> =
            env.storage().instance().get(&DataKey::Owner).unwrap();
        // A signature made with any other context does not verify.
        let context = Bytes::from_slice(&env, CONTEXT);
        // Panics if the signature is not valid, which fails the authorization.
        env.crypto()
            .ml_dsa_65_verify(&public_key, &signature_payload.into(), &signature, &context);
        Ok(())
    }
}

mod test;
```

What to notice:

- **`CustomAccountInterface`** makes the compiler check that `__check_auth` has the signature the host expects. `__check_auth` must not call `require_auth` on the contract's own address (infinite recursion).
- **The signature type is the raw 3309 bytes.** The client puts exactly those bytes in the authorization entry as an `ScVal` of type `Bytes` (see [client-signing.md](client-signing.md)). A real account with several signers needs a richer type, such as a map or an enum per signer type.
- **The message is the 32-byte `signature_payload`**, signed with pure ML-DSA (not HashML-DSA). An empty context is still safe here: the payload is the hash of the authorization entry's preimage, which already binds the network ID, a nonce, an expiration ledger and the invocation tree. A V2 entry's payload also binds the account address. A legacy entry's payload doesn't, and the network still accepts legacy entries: if two accounts share a key and the call doesn't name the account, a legacy signature made for one also works for the other ([CAP-71-02](https://github.com/stellar/stellar-protocol/blob/master/core/cap-0071-02.md)). Give each account its own key. A non-empty, application-specific context adds domain separation against the same key signing the same 32 bytes in another application; if you use one, it is a format decision that every signer must follow.
- **Failure is a host error.** A wrong signature traps inside `ml_dsa_65_verify` with `Error(Crypto, InvalidInput)`, not with a contract error code. That is what `try_invoke_contract_check_auth` returns in tests. Simulation and the network report the failed authorization as `Error(Auth, InvalidAction)`.
- **Other parameter sets** follow the same pattern with `ml_dsa_44_verify` (`BytesN<1312>`, `BytesN<2420>`) and `ml_dsa_87_verify` (`BytesN<2592>`, `BytesN<4627>`).

### Tests

`__check_auth` isn't a regular entry point, so tests call `env.try_invoke_contract_check_auth`, which runs the same path the host runs during `require_auth`. Derive keys from fixed seeds so the tests are deterministic.

```rust
#![cfg(test)]
extern crate std;

use ml_dsa::{ExpandedSigningKey, MlDsa65};
use soroban_sdk::xdr::{ScErrorCode, ScErrorType};
use soroban_sdk::Error;
use soroban_sdk::Val;
use soroban_sdk::{testutils::BytesN as _, vec, Address, BytesN, Env, IntoVal};

use crate::{MlDsaAccount, MlDsaAccountArgs, CONTEXT, PUBLIC_KEY_LEN, SIGNATURE_LEN};

fn generate_keypair(seed: u8) -> ExpandedSigningKey<MlDsa65> {
    ExpandedSigningKey::from_seed(&[seed; 32].into())
}

fn sign(
    e: &Env,
    signer: &ExpandedSigningKey<MlDsa65>,
    payload: &BytesN<32>,
    context: &[u8],
) -> Val {
    let signature = signer
        .sign_deterministic(payload.to_array().as_slice(), context)
        .unwrap();
    BytesN::<SIGNATURE_LEN>::from_array(e, &signature.encode().into()).into_val(e)
}

fn create_account(e: &Env, signer: &ExpandedSigningKey<MlDsa65>) -> Address {
    let public_key =
        BytesN::<PUBLIC_KEY_LEN>::from_array(e, &signer.verifying_key().encode().into());
    e.register(MlDsaAccount, MlDsaAccountArgs::__constructor(&public_key))
}

fn invalid_signature_error() -> Error {
    Error::from_type_and_code(ScErrorType::Crypto, ScErrorCode::InvalidInput)
}

#[test]
fn test_valid_signature() {
    let env = Env::default();
    let signer = generate_keypair(0);
    let account = create_account(&env, &signer);

    let payload = BytesN::random(&env);
    assert_eq!(
        env.try_invoke_contract_check_auth::<Error>(
            &account,
            &payload,
            sign(&env, &signer, &payload, CONTEXT),
            &vec![&env],
        ),
        Ok(())
    );
}

#[test]
fn test_signature_with_non_empty_context() {
    let env = Env::default();
    let signer = generate_keypair(0);
    let account = create_account(&env, &signer);

    let payload = BytesN::random(&env);
    assert_eq!(
        env.try_invoke_contract_check_auth::<Error>(
            &account,
            &payload,
            sign(&env, &signer, &payload, b"some-context"),
            &vec![&env],
        ),
        Err(Ok(invalid_signature_error()))
    );
}
```

Cover at least four cases, each as its own test with an exact `assert_eq!`: the owner's valid signature passes; a signature from another key, a signature over another payload, and a signature with another context each fail with `Error(Crypto, InvalidInput)`. The [full test file](https://github.com/stellar/soroban-examples/blob/main/ml_dsa_account/src/test.rs) has all four.

A test that goes through a `try_` client call gets a third code. With `soroban-sdk` 30, every failed authorization there returns `Error(Context, InvalidAction)`: no authorization at all (for example an `upgrade` guarded by `env.current_contract_address().require_auth()`), a wrong key, or a wrong payload. It is not `Error(Auth, InvalidAction)` and not the `Error(Crypto, InvalidInput)` that `try_invoke_contract_check_auth` returns. Assert the code your test actually produces.

### Build and deploy

```sh
# in a soroban-examples checkout, run this inside ml_dsa_account/ (each example is its own crate)
stellar contract build

stellar contract deploy \
  --wasm target/wasm32v1-none/release/soroban_ml_dsa_account_contract.wasm \
  --source-account alice \
  --network testnet \
  -- \
  --public_key <PUBLIC_KEY_HEX>
```

`<PUBLIC_KEY_HEX>` is the 1952-byte ML-DSA-65 public key as hex. The Stellar CLI doesn't generate ML-DSA keys; [client-signing.md](client-signing.md#generate-a-key) shows how in five languages. The `--source-account` that deploys still signs with Ed25519; only the new account's own authorization is post-quantum.

### From the minimal example to a real account

The example is deliberately one key. A wallet needs more, and each addition is a place where the post-quantum protection can leak:

- **One signer type per parameter set.** Store which set each key uses (for example `MlDsa65(BytesN<1952>)` and `MlDsa87(BytesN<2592>)` as enum variants) so the account can move from ML-DSA-65 to ML-DSA-87 later by adding a key. A single hard-coded key length makes that a contract rewrite.
- **Hybrid rules.** To require both an Ed25519 (or passkey) signature and an ML-DSA signature, say so in the account logic: a multisig with a threshold of 2 over the two keys, or a rule that names both signers. If your signers are a list where any one is enough, adding ML-DSA protects nothing (see [SKILL.md pitfall 1](SKILL.md#pitfalls-shared-by-every-setup)).
- **Rotation and recovery.** Give the account functions to add and remove ML-DSA signers, authorized by the account itself (`env.current_contract_address().require_auth()`). Protect them at the same level as the actions they unlock: if a passkey alone can replace the ML-DSA key, a quantum attacker who forges the passkey can too.
- **Full key or hash.** Storing the full public key costs rent per signer (Crossmint measured a 2172-byte stored entry for ML-DSA-65, about 0.36 XLM to add). Storing `sha256(public_key)` keeps storage small, but then every signature must carry the full key (about 5 KB per ML-DSA-65 authorization) and the contract must hash it and compare before verifying.
- **Events.** If the account emits the full public key when a signer is added, the 16,384-byte per-transaction event limit caps how many keys one transaction can add (7 ML-DSA-65 or 5 ML-DSA-87 keys in Crossmint's design).

[Crossmint's smart account](https://github.com/crossmint/stellar-smart-account) is a production implementation of these points: ML-DSA-65 and ML-DSA-87 signer types, hybrid protection through a threshold-2 multisig over an Ed25519 and an ML-DSA key, and an empty context. Read it before you design your own.

### Add ML-DSA to a deployed custom account

An account that's already in use can add ML-DSA and keep its `C...` address, balances and signers, by replacing its own Wasm with `update_current_contract`. This only works if the account already has an upgrade function. If it doesn't, ML-DSA means a new account at a new `C...` address.

1. **Update the toolchain** to `soroban-sdk` 30 and Stellar CLI 30, as its own change, with the existing tests passing.
2. **Write the new version**: ML-DSA signer types, verification in `__check_auth`, functions to add and remove ML-DSA signers, and a way to require ML-DSA together with an existing key.
3. **Plan the storage migration.** The new code runs against the old code's storage. If a stored type changes, convert it in a migration step that runs right after the upgrade, and block other upgrades until it finishes. The [storage migration guide](https://developers.stellar.org/docs/build/guides/storage/migrate-contract-storage) covers lazy and eager patterns.
4. **Test the upgrade against the Wasm your users actually run**, not just against current source, and check the end state.
5. **Upgrade, then add the signer**: upload the new Wasm, call the upgrade and migration functions (authorized by the current signers), then add the ML-DSA signer, test it with a small action, and only then remove or weaken the old paths, in a separate transaction.

#### Worked example: Crossmint v2 to v3

Crossmint released [v3.0.0](https://github.com/crossmint/stellar-smart-account/releases/tag/v3.0.0) on December 14, 2026, adding ML-DSA-65 and ML-DSA-87 signer types ([PR #141](https://github.com/crossmint/stellar-smart-account/pull/141)). A v2 account upgrades by calling `upgrade()` and then `migrate(V2ToV3)`, keeping its address. One caveat from the release notes: a v2 signer that uses an `ExternalValidatorPolicy` can still be revoked and updated after the upgrade, but it can't authorize anything until `update_signer` replaces the policy. On December 17, 2026, MoneyGram completed a post-quantum signed transaction on Stellar Mainnet with a Crossmint wallet ([Crossmint announcement](https://www.crossmint.com/announcement/post-quantum-signers-stellar-moneygram)). Stellar docs pages written before the release may still say v3 is unreleased.

Crossmint's own measurements from that pull request, on the SDK 30 test host with Mainnet network settings. They predate the review fixes that went into v3.0.0. Use them as a reference point and measure your own account by simulating signed transactions:

| Signer | `__check_auth` CPU instructions | Stored signer entry | Cost to add a signer |
|---|---|---|---|
| Ed25519 | 0.84 M | 252 bytes | about 0.042 XLM |
| secp256r1 | 3.09 M | not reported | not reported |
| ML-DSA-65 | 2.74 M | 2172 bytes | about 0.36 XLM |
| ML-DSA-87 | 4.37 M | 2812 bytes | about 0.47 XLM |

The cost to add a signer is almost all the rent the new storage entry prepays.

## Wallets and frameworks that already use ML-DSA

Most of these are community projects, some in beta or demo stage. Listing one isn't an endorsement.

- **Crossmint** ([stellar-smart-account](https://github.com/crossmint/stellar-smart-account)): its own smart account contract, not OpenZeppelin's. v3.0.0 (released December 14, 2026) adds ML-DSA-65 and ML-DSA-87 signer types with an empty context; v2 accounts upgrade in place. See [the worked example](#worked-example-crossmint-v2-to-v3).
- **Nido** ([nido.fyi](https://nido.fyi), [source](https://github.com/nidohq/nido)): a passkey wallet on the [Perch](https://github.com/stellar-registry/perch) smart account framework. New accounts get a hybrid signer by default: every rule requires both the passkey's P-256 signature and an ML-DSA-65 signature. The ML-DSA key is derived from the passkey's WebAuthn PRF output, so nothing is stored and one passkey prompt makes both signatures; recovery through trusted friends replaces both keys; where the passkey has no PRF, the account falls back to the passkey alone. Live on testnet, with Mainnet planned. Not externally audited yet.
- **Manatee Wallet** ([source](https://github.com/lightsail-network/manatee-wallet)): a passkey-only smart account wallet with no extension and no backend, in beta, with contracts on Mainnet and testnet and no outside audit yet. It uses ML-DSA three ways: native ML-DSA passkeys where the password manager supports them, an ML-DSA-87 signer next to a P-256 passkey where it doesn't, and a 24-word ML-DSA-87 recovery code that works with an open-source recovery tool. Its native ML-DSA passkeys sign WebAuthn data through a separate verifier, not the raw payload.
- **Partners SDF lists** on [stellar.org/quantum-readiness](https://stellar.org/quantum-readiness) as supporting post-quantum signatures on Stellar: Crossmint, Utila and Volta Circuit. The [Ecosystem Directory](https://stellar.org/ecosystem) tags more under "Quantum Signature".
