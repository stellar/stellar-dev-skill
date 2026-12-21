# ML-DSA in a Custom Account Contract

Your own account contract that verifies an ML-DSA signature in `__check_auth`, and how an account that is already deployed gets ML-DSA without changing its address. Companion to [SKILL.md](SKILL.md). For OpenZeppelin smart accounts, which add ML-DSA without new account code, read [smart-accounts.md](smart-accounts.md) instead.

> Implementing a contract account needs a very good understanding of Soroban authorization, plus rigorous testing and review. The code below is the official minimal example: one key, no rotation, no recovery, no policy. Use it as an API reference, not as a wallet.

## Toolchain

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

## The minimal account: one ML-DSA-65 key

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
- **The message is the 32-byte `signature_payload`**, signed with pure ML-DSA (not HashML-DSA). An empty context is still safe here: the payload is the hash of the authorization entry's preimage, which already binds the network ID, a nonce, an expiration ledger and the invocation tree. A non-empty, application-specific context adds domain separation against the same key signing the same 32 bytes in another application; if you use one, it is a format decision that every signer must follow.
- **Failure is a host error.** A wrong signature traps inside `ml_dsa_65_verify` with `Error(Crypto, InvalidInput)`, not with a contract error code. That is what `try_invoke_contract_check_auth` returns in tests. Simulation and the network report the failed authorization as `Error(Auth, InvalidAction)`.
- **Other parameter sets** follow the same pattern with `ml_dsa_44_verify` (`BytesN<1312>`, `BytesN<2420>`) and `ml_dsa_87_verify` (`BytesN<2592>`, `BytesN<4627>`).

## Tests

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

A test that calls an account function with no authorization at all (for example an `upgrade` guarded by `env.current_contract_address().require_auth()`) gets a third code. With `soroban-sdk` 30, the `try_` client call returns `Error(Context, InvalidAction)`, not `Error(Auth, InvalidAction)` and not the `Error(Crypto, InvalidInput)` of a bad signature. Assert the code your test actually produces.

## Build and deploy

```sh
stellar contract build
# inside the soroban-examples workspace, add --package soroban-ml-dsa-account-contract

stellar contract deploy \
  --wasm target/wasm32v1-none/release/soroban_ml_dsa_account_contract.wasm \
  --source-account alice \
  --network testnet \
  -- \
  --public_key <PUBLIC_KEY_HEX>
```

`<PUBLIC_KEY_HEX>` is the 1952-byte ML-DSA-65 public key as hex. The Stellar CLI doesn't generate ML-DSA keys; [client-signing.md](client-signing.md#generate-a-key) shows how in five languages. The `--source-account` that deploys still signs with Ed25519; only the new account's own authorization is post-quantum.

## From the minimal example to a real account

The example is deliberately one key. A wallet needs more, and each addition is a place where the post-quantum protection can leak:

- **One signer type per parameter set.** Store which set each key uses (for example `MlDsa65(BytesN<1952>)` and `MlDsa87(BytesN<2592>)` as enum variants) so the account can move from ML-DSA-65 to ML-DSA-87 later by adding a key. A single hard-coded key length makes that a contract rewrite.
- **Hybrid rules.** To require both an Ed25519 (or passkey) signature and an ML-DSA signature, say so in the account logic: a multisig with a threshold of 2 over the two keys, or a rule that names both signers. If your signers are a list where any one is enough, adding ML-DSA protects nothing (see [SKILL.md pitfall 1](SKILL.md#pitfalls-shared-by-every-setup)).
- **Rotation and recovery.** Give the account functions to add and remove ML-DSA signers, authorized by the account itself (`env.current_contract_address().require_auth()`). Protect them at the same level as the actions they unlock: if a passkey alone can replace the ML-DSA key, a quantum attacker who forges the passkey can too.
- **Full key or hash.** Storing the full public key costs rent per signer (Crossmint measured a 2172-byte stored entry for ML-DSA-65, about 0.36 XLM to add). Storing `sha256(public_key)` keeps storage small, but then every signature must carry the full key (about 5 KB per ML-DSA-65 authorization) and the contract must hash it and compare before verifying.
- **Events.** If the account emits the full public key when a signer is added, the 16,384-byte per-transaction event limit caps how many keys one transaction can add (7 ML-DSA-65 or 5 ML-DSA-87 keys in Crossmint's design).

[Crossmint's smart account](https://github.com/crossmint/stellar-smart-account) is a production implementation of these points: ML-DSA-65 and ML-DSA-87 signer types, hybrid protection through a threshold-2 multisig over an Ed25519 and an ML-DSA key, and an empty context. Read it before you design your own.

## Add ML-DSA to a deployed custom account

An account that's already in use can add ML-DSA and keep its `C...` address, balances and signers, by replacing its own Wasm with `update_current_contract`. This only works if the account already has an upgrade function. If it doesn't, ML-DSA means a new account at a new `C...` address.

1. **Update the toolchain** to `soroban-sdk` 30 and Stellar CLI 30, as its own change, with the existing tests passing.
2. **Write the new version**: ML-DSA signer types, verification in `__check_auth`, functions to add and remove ML-DSA signers, and a way to require ML-DSA together with an existing key.
3. **Plan the storage migration.** The new code runs against the old code's storage. If a stored type changes, convert it in a migration step that runs right after the upgrade, and block other upgrades until it finishes. The [storage migration guide](https://developers.stellar.org/docs/build/guides/storage/migrate-contract-storage) covers lazy and eager patterns.
4. **Test the upgrade against the Wasm your users actually run**, not just against current source, and check the end state.
5. **Upgrade, then add the signer**: upload the new Wasm, call the upgrade and migration functions (authorized by the current signers), then add the ML-DSA signer, test it with a small action, and only then remove or weaken the old paths, in a separate transaction.

### Worked example: Crossmint v2 to v3

Crossmint released [v3.0.0](https://github.com/crossmint/stellar-smart-account/releases/tag/v3.0.0) on December 14, 2026, adding ML-DSA-65 and ML-DSA-87 signer types ([PR #141](https://github.com/crossmint/stellar-smart-account/pull/141)). A v2 account upgrades by calling `upgrade()` and then `migrate(V2ToV3)`, keeping its address. One caveat from the pull request: a v2 signer that uses an `ExternalValidatorPolicy` doesn't decode after the upgrade, so the migration assumes no account uses that policy. On December 17, 2026, MoneyGram completed a post-quantum signed transaction on Stellar Mainnet with a Crossmint wallet ([Crossmint announcement](https://www.crossmint.com/announcement/post-quantum-signers-stellar-moneygram)). Some Stellar docs pages written before the release still say v3 is unreleased.

Crossmint's own measurements, on the SDK 30 test host with Mainnet network settings. Use them as a reference point and measure your own account by simulating signed transactions:

| Signer | `__check_auth` CPU instructions | Stored signer entry | Cost to add a signer |
|---|---|---|---|
| Ed25519 | 0.84 M | 252 bytes | about 0.042 XLM |
| secp256r1 | 3.09 M | not reported | not reported |
| ML-DSA-65 | 2.74 M | 2172 bytes | about 0.36 XLM |
| ML-DSA-87 | 4.37 M | 2812 bytes | about 0.47 XLM |

The cost to add a signer is almost all the rent the new storage entry prepays.
