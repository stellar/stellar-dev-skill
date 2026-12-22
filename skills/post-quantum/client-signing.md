# Signing with ML-DSA from a Client

Generating ML-DSA keys, signing a Soroban authorization entry for a contract account, getting the transaction through simulation and submission, and keeping the keys safe. Companion to [SKILL.md](SKILL.md).

The Stellar SDKs, the Stellar CLI and most wallets don't create ML-DSA keys or signatures yet. Bring a signing library, and let the Stellar SDK do everything else.

## Pick a library

Each of these signs pure ML-DSA with an empty context by default, which is what the [ML-DSA Account example](contract-accounts.md#the-minimal-account-one-ml-dsa-65-key) expects:

| Language | Library | ML-DSA-65 entry point |
|---|---|---|
| JavaScript / TypeScript | [`@noble/post-quantum`](https://www.npmjs.com/package/@noble/post-quantum), pure JS for Node.js and browsers | `ml_dsa65` from `@noble/post-quantum/ml-dsa.js` |
| Python | [`cryptography`](https://cryptography.io/) 48.0.0 or later | `MLDSA65PrivateKey` |
| Go | [`github.com/cloudflare/circl`](https://pkg.go.dev/github.com/cloudflare/circl/sign/mldsa/mldsa65) | `sign/mldsa/mldsa65` |
| Java | [Bouncy Castle](https://www.bouncycastle.org/) (`bcprov-jdk18on`), or the JDK itself from Java 24 ([JEP 497](https://openjdk.org/jeps/497)) | `MLDSAPrivateKeyParameters` and `MLDSASigner`, or `KeyPairGenerator.getInstance("ML-DSA-65")` |
| Rust | [`ml-dsa`](https://crates.io/crates/ml-dsa) | `MlDsa65` |

The [ML-DSA Account docs page](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/ml-dsa-account#generate-a-keypair) has key generation code for all five. Whatever the language, check three things before signing for a contract: the parameter set matches the account's key, the context matches the account's context byte for byte, and the library signs pure ML-DSA (not HashML-DSA).

Two Java details. Bouncy Castle moved the ML-DSA classes: the docs page's imports (`org.bouncycastle.pqc.crypto.mldsa`, pinned to 1.80) compile through 1.85.2 and fail from 1.86, where the classes live in `org.bouncycastle.crypto.params` and `org.bouncycastle.crypto.signers` (both there since 1.84). With the JDK, `getPublic().getEncoded()` returns an X.509 structure, 1974 bytes for ML-DSA-65, and the raw public key is its last 1952 bytes.

## Generate a key

An ML-DSA key pair comes from a 32-byte seed. Anyone with the seed can recreate the private key, so treat the seed like any secret key.

```ts
import { ml_dsa65 } from "@noble/post-quantum/ml-dsa.js";
import { randomBytes } from "node:crypto";

const seed = randomBytes(32); // keep secret: it recreates the whole key pair
const { publicKey, secretKey } = ml_dsa65.keygen(seed);
// publicKey: 1952 bytes. Pass it as hex to the account's constructor.
// secretKey: 4032 bytes. Derived from the seed; store the seed, not this.
```

In a browser, use `crypto.getRandomValues(new Uint8Array(32))` for the seed.

## Sign an authorization entry in JavaScript

The flow for a contract account has four steps. The one people skip is the second simulation.

1. **Simulate** the transaction. This records the authorization entries the contract account must sign.
2. **Sign** the account's entries with ML-DSA through `authorizeEntry`. Its callback receives the 32-byte `signature_payload` as the second argument, and returning `{ signatureScVal }` writes your bytes into the entry as they are.
3. **Simulate again** with the signed entries, in enforcing mode. Only this simulation runs `__check_auth`, so only it meters the ML-DSA verification.
4. **Assemble** the transaction with the second simulation's resources, sign the envelope with the fee payer, and send it.

This is a complete transfer of XLM out of an ML-DSA-65 contract account built from the [ML-DSA Account example](contract-accounts.md#the-minimal-account-one-ml-dsa-65-key), with `@stellar/stellar-sdk` 17 and `@noble/post-quantum`:

```ts
import {
  Address,
  Asset,
  BASE_FEE,
  Keypair,
  Networks,
  Operation,
  TransactionBuilder,
  authorizeEntry,
  inspectAuthEntry,
  nativeToScVal,
  rpc,
  xdr,
} from "@stellar/stellar-sdk";
import { ml_dsa65 } from "@noble/post-quantum/ml-dsa.js";

const server = new rpc.Server("https://soroban-testnet.stellar.org");
const networkPassphrase = Networks.TESTNET;

// Must match the contract's CONTEXT byte for byte (empty in the ML-DSA Account example).
const CONTEXT = new Uint8Array();

export async function transferFromMlDsaAccount(opts: {
  account: string; // the C... contract account
  secretKey: Uint8Array; // its ML-DSA-65 secret key
  to: string; // a G... or C... address
  stroops: bigint;
  feePayer: Keypair; // a funded G... account; it signs the envelope with Ed25519
}) {
  const call = {
    contract: Asset.native().contractId(networkPassphrase),
    function: "transfer",
    args: [
      Address.fromString(opts.account).toScVal(),
      Address.fromString(opts.to).toScVal(),
      nativeToScVal(opts.stroops, { type: "i128" }),
    ],
  };
  const build = async (auth?: xdr.SorobanAuthorizationEntry[]) =>
    new TransactionBuilder(await server.getAccount(opts.feePayer.publicKey()), {
      fee: BASE_FEE,
      networkPassphrase,
    })
      .addOperation(Operation.invokeContractFunction(auth ? { ...call, auth } : call))
      .setTimeout(120)
      .build();

  // 1. Recording simulation: returns the authorization entries to sign.
  const recorded = await server.simulateTransaction(await build());
  if (!rpc.Api.isSimulationSuccess(recorded)) throw new Error(recorded.error);

  // 2. Sign only the contract account's entries, with ML-DSA-65.
  const { sequence } = await server.getLatestLedger();
  const validUntil = sequence + 100; // about 8 minutes
  const auth = await Promise.all(
    recorded.result!.auth.map((entry) =>
      inspectAuthEntry(entry).address !== opts.account
        ? entry
        : authorizeEntry(
            entry,
            async (_preimage, payload) => ({
              signatureScVal: xdr.ScVal.scvBytes(
                ml_dsa65.sign(payload, opts.secretKey, { context: CONTEXT }),
              ),
            }),
            validUntil,
            networkPassphrase,
          ),
    ),
  );

  // 3. Enforcing simulation with the signed entries: this one runs __check_auth.
  const signedTx = await build(auth);
  const enforced = await server.simulateTransaction(signedTx, undefined, "enforce");
  if (!rpc.Api.isSimulationSuccess(enforced)) throw new Error(enforced.error);

  // 4. Submit with the enforced resources. The fee payer signs the envelope.
  const tx = rpc.assembleTransaction(signedTx, enforced).build();
  tx.sign(opts.feePayer);
  const sent = await server.sendTransaction(tx);
  if (sent.status !== "PENDING") throw new Error(`send failed: ${sent.status}`);
  return server.pollTransaction(sent.hash);
}
```

Why it's written this way:

- **Don't hash the preimage yourself.** Since CAP-71, simulation returns `SOROBAN_CREDENTIALS_ADDRESS_V2` entries by default, and their payload uses a different preimage (`ENVELOPE_TYPE_SOROBAN_AUTHORIZATION_WITH_ADDRESS`) from legacy entries. A signer that builds the legacy preimage by hand produces signatures the network rejects with `Error(Auth, InvalidAction)`. Older examples also break in another way: `@stellar/stellar-sdk` 17 exposes XDR fields as properties (`entry.credentials.type`), so SDK 16 method calls such as `entry.credentials()` throw. `authorizeEntry` reads the entry and hands the callback the right 32 bytes (the second callback argument and `signatureScVal` need `@stellar/stellar-sdk` 16.2.0 or later; `inspectAuthEntry` needs 16.1.0).
- **Use an SDK release that knows Protocol 30.** `@stellar/stellar-sdk` before 17.3.0 (before 16.4.0 on the 16.x line) can't decode a Protocol 30 ledger header, so `getLatestLedger` throws an XDR error before anything is signed.
- **Sign only your account's entries.** A transaction can carry entries for other addresses too. `authorizeEntry` already leaves source-account entries alone; the `inspectAuthEntry` check keeps the ML-DSA key off everyone else's.
- **The signature `ScVal` is whatever the account's `__check_auth` decodes.** For the ML-DSA Account example that is the 3309 bytes as `Bytes`. A multi-signer account usually wants a map or vector; an OpenZeppelin smart account wants an `AuthPayload` and signs a different digest (see [contract-accounts.md](contract-accounts.md#signing-from-a-client)).
- **The resources come from the enforcing simulation.** If you submit with the first simulation's resources, the network runs the ML-DSA verification the simulation never measured, and the transaction fails with `INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED` even though the signature is valid. The fee is still charged. On testnet, the same XLM transfer reserved 0.54 M CPU instructions in the first simulation and 3.44 M in the enforcing one.
- **A bad signature fails the enforcing simulation, before any fee.** A wrong key, payload or context fails it with `Error(Auth, InvalidAction)`: the host turns the trap inside `__check_auth` into a failed authorization. (Unit tests that call `try_invoke_contract_check_auth` see the inner `Error(Crypto, InvalidInput)` instead.)
- **Check locally first when debugging.** `ml_dsa65.verify(signature, payload, publicKey, { context: CONTEXT })` returns `false` for a context or key mismatch without a network round trip.

## Fee payers, relayers and transaction size

- The envelope still needs a `G...` source account and fee payer that sign with Ed25519. That holds for fee-bump transactions and for relayers such as the [OpenZeppelin Relayer](https://docs.openzeppelin.com/relayer/stellar): the relayer submits, the contract account authorizes through its own entry. The relayer's Ed25519 key can't authorize anything on the ML-DSA account unless the account lists it as a signer.
- An ML-DSA-65 signature adds 3309 bytes to the transaction, an ML-DSA-87 signature 4627 bytes. A verifier design that sends the public key with each signature adds the key too (1952 or 2592 bytes). Transaction size is part of the fee, so simulate to see the real cost.

## Key custody and recovery

Stellar can't recover a lost ML-DSA key. The account's own rules decide what happens, so plan it before users hold keys.

- **Where the seed lives.** Hardware wallet and passkey support for ML-DSA is early, so expect most ML-DSA keys to live in software for now. Decide where the seed is stored, how it is encrypted, and who can reach it.
- **Derive from a passkey.** Some wallets store no ML-DSA seed at all: Nido derives the ML-DSA key from the passkey's WebAuthn PRF output each time it signs, so a synced passkey brings the same key to the owner's other devices and one passkey prompt produces both signatures. PRF support varies by authenticator, so plan a fallback. Native ML-DSA passkeys are starting to appear: Manatee uses them where the password manager supports them ([RFC 9964](https://www.rfc-editor.org/info/rfc9964/)).
- **Make keys replaceable.** The account needs functions to add a new ML-DSA signer and remove the old one, authorized by the account itself.
- **Protect the recovery path as much as the funds.** If a passkey alone can replace the ML-DSA key, a quantum attacker who forges the passkey can replace it too.
- **Don't make ML-DSA the only signer until users have a backup.** A lost seed then means a locked account. Manatee, for example, gives users a 24-word ML-DSA-87 recovery code that works with an open-source recovery tool.

## Context strings

The FIPS 204 context (0 to 255 bytes) is part of every signature. There is no Stellar-wide standard yet, and these are live or published today:

| Project | Parameter sets | Context |
|---|---|---|
| ML-DSA Account example (soroban-examples) | ML-DSA-65 | empty |
| Crossmint smart account v3 | ML-DSA-65, ML-DSA-87 | empty |
| Post-quantum Stellar tour ([kalepail/pq-wallet-tour](https://github.com/kalepail/pq-wallet-tour)) | ML-DSA-65 | `stellar-pq-account:v1` |
| Nido and the ML-DSA smart account demo | ML-DSA-65 | `nido-mldsa-v1` |
| Manatee Wallet (raw ML-DSA signers) | ML-DSA-44, ML-DSA-65, ML-DSA-87 | `manatee-wallet/v1` |
| A Mainnet contract found in [Discussion #2091](https://github.com/orgs/stellar/discussions/2091) (project not named) | not stated | `steq/v1` |

Signatures made for one of these don't verify against another. An empty context is safe for Soroban authorization because the payload already binds the network, nonce, expiration and invocation; an application-specific context adds separation against the same key signing the same bytes elsewhere. Whatever you choose, publish it with the key and signature formats so other wallets can sign for the account. [Discussion #2091](https://github.com/orgs/stellar/discussions/2091) proposes one standard context for Soroban authorization signatures.
