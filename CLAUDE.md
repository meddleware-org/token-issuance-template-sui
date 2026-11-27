# CLAUDE.md — token_issuance_template Package

This package is a **generic Sui coin template and deployment system**. It is not itself deployed; instead, it generates concrete, immutable coin packages for production use.

---

## Purpose and Scope

**What it is:**

- A reusable template for generating Sui coin packages with a fixed code identity and a supply and metadata policy chosen at generation.
- A complete deployment pipeline (Walrus upload → generation → build → test → publish → governance transfer).
- A foundation for any coin type an application needs (e.g. a share token, governance token, or stablecoin).

**What it is not:**

- A standalone coin system. All minting/burning logic lives in the downstream packages that consume the coin type.
- Upgradable. The template itself is never deployed. A generated coin's UpgradeCap is burned after publication once the operator confirms (`BURN`); declining keeps it, and the deploy summary reports which.
- Flexible. Symbol, name and decimals are fixed at publish by design; description and icon URL are fixed too under the `frozen` metadata policy and otherwise editable by the `MetadataCap` holder.

---

## Design Philosophy

### Immutability First

The entire coin system is designed around immutability as a feature, not a limitation:

- **Core metadata is permanent.** Symbol, name and decimals are set once at deployment and cannot change; with the `frozen` metadata policy so are the description and icon URL (the `MetadataCap` is deleted in `init`). This is intentional.
- **Package code is frozen.** The UpgradeCap is burned after publication (typed `BURN` confirmation, or `--confirm-immutable` for `publish.sh`), making the package code permanently immutable; the recorded state, never an assumption, is reported.
- **Type identity is stable.** The coin type (`<PACKAGE_ID>::<MODULE_NAME>::<STRUCT_NAME>`) is a global, permanent anchor that downstream systems and users depend on.

This design ensures the coin type is a trust commitment that cannot be altered unilaterally.

### Separation of Concerns

- **This package:** Type definition, initialization, metadata commitment. Nothing else.
- **Downstream consumer packages:** Minting, burning, accounting, application logic.
- **The Walrus storage packages (`@meddleware/walrus-storage-client`):** Off-chain asset storage (icons, extended descriptions).

This separation keeps the coin primitive minimal and auditable.

### Buildable Placeholders

The template uses valid, compilable placeholder values:

- `token_issuance_template::token_issuance_template` (valid module identifier)
- `TOKEN_ISSUANCE_TEMPLATE` (valid struct identifier)
- `0u8` (valid decimals literal)
- `b"TEMPLATE"` (valid byte string literals)

This ensures:

1. The template always compiles and passes tests as-is.
2. The generator's substitution logic is simple (sed-based, auditable).
3. Concrete instances inherit the template's test coverage.

---

## Structure and Files

```text
.
├── Move.toml                    # Template package manifest
├── Move.lock                    # Framework pin; shipped, and copied into generated packages
├── sources/
│   └── token_issuance_template.move       # Template source with inline tests
├── scripts/
│   ├── 01_preflight.sh          # Deploy pipeline phase 1
│   ├── 02_upload_image.sh       # Deploy pipeline phase 2 (Walrus)
│   ├── 03_create_token.sh       # Generator: template → concrete instance
│   ├── deploy_token.sh          # Full deployment pipeline
│   └── build-bytecode.sh        # Rebuild / --check the shipped bytecode
├── templates/                   # Source of the generated files (the template itself has no scripts/publish.sh)
│   ├── gitignore                # Copied as .gitignore into generated packages (no Move.lock entry)
│   ├── publish.sh               # Copied into generated packages as scripts/publish.sh
│   ├── README.md, CLAUDE.md, AGENTS.md, deployments.md   # Substituted into generated packages
│   └── LICENSE-0BSD             # Bundled default licence text
├── bytecode/                    # Shipped compiled module + build-info.json (see below)
├── tests/generator.test.sh      # Shell tests: generator + burn reporting against a stub `sui`
├── docs/                        # IMPLEMENTATION_GUIDE.md, WALRUS.md, onchain/, audit/ (not shipped)
├── README.md                    # User-facing reference and feature overview
├── AGENTS.md, SECURITY.md       # Pointer to CLAUDE.md, security policy
└── CLAUDE.md                    # This file (the single instruction file)

my_token/         # Example: a generated concrete instance
├── Move.toml
├── Move.lock                   # The template's pin, root entry renamed (an existing one is kept)
├── sources/
│   └── mytoken.move            # Concrete: all placeholders substituted
├── scripts/
│   └── publish.sh              # Copy of templates/publish.sh
├── deployments.md               # Post-deployment artefact IDs (filled in after each deploy)
└── build/
```

---

## Files and Responsibilities

### `Move.toml` — Package Manifest

- Minimal: no dependencies beyond Sui framework.
- Package name and address alias: `token_issuance_template`.
- Generated instances have concrete names (e.g., `my_token`).

### `sources/token_issuance_template.move` — Template Source

- **Exports:** Nothing public. All functionality is used via the coin registry system.
- **Defines:** `TOKEN_ISSUANCE_TEMPLATE` (type witness), `init()` (one-time-use initialization).
- **Tests:** Six inline unit tests (`init_with` takes the policy as arguments so each combination is testable). One checks whatever constants the package was generated with against the registry's `Currency` (`is_supply_fixed`, `is_metadata_cap_deleted`, `total_supply`), so generated instances inherit a test that stays true after patching; do not write tests that assume the shipped defaults.
- **Constraints:**
  - Uses `coin_registry::new_currency_with_otw()` to bind the coin type to this package.
  - Applies the supply and metadata policy itself, in the publish transaction (the patchable constants `INITIAL_SUPPLY`, `FIXED_SUPPLY`, `FROZEN_METADATA`): mints the initial supply to the sender; `FIXED_SUPPLY` → `make_supply_fixed` (the registry takes the `TreasuryCap`; the framework aborts if nothing was minted); `FROZEN_METADATA` → `finalize_and_delete_metadata_cap`; otherwise `finalize` claims a live `MetadataCap` for the sender.
  - Never moves policy into a later transaction: a policy applied after publish leaves a window in which the cap exists, and a freshly shared `Currency` cannot be borrowed `&mut` in the PTB that shares it.
  - The two booleans keep DIFFERENT default values (`true` / `false`): equal constants share one pool entry and could not be patched independently.

**Key decision:** Tests are inline (`#[test]` attributes in the same file) rather than in a separate `tests/` directory. This keeps the package minimal and allows test coverage to be inherited by generated instances.

### `scripts/03_create_token.sh` — Generator

**Purpose:** Transform the template into a concrete coin package.

**Input:** 8 required environment variables (all non-empty), plus the optional supply, metadata, project and licence variables (`TOKEN_INITIAL_SUPPLY`, `TOKEN_SUPPLY_POLICY`, `TOKEN_METADATA_POLICY`, `TOKEN_PROJECT_NAME`, licence settings; see README):

- `TOKEN_PACKAGE_NAME`, `TOKEN_MODULE_NAME`, `TOKEN_STRUCT_NAME`
- `TOKEN_SYMBOL`, `TOKEN_NAME`, `TOKEN_DESCRIPTION`
- `TOKEN_DECIMALS`, `TOKEN_ICON_URL`
- `--output-dir` flag

**Output:** A complete, ready-to-build Move package in the output directory.

**Mechanism:**

1. Validates all env vars are set (colon expansion: fails on unset AND empty).
2. Creates output directory with `sources/` and `scripts/` subdirectories.
3. Copies and substitutes `Move.toml` (package name only) and carries `Move.lock` (the root pin renamed; an existing instance lock is kept).
4. Copies `templates/publish.sh` (identifier substitution only).
5. Copies and substitutes `token_issuance_template.move` with all 8 replacements:
   - Module path: `token_issuance_template::token_issuance_template` → `$TOKEN_PACKAGE_NAME::$TOKEN_MODULE_NAME`
   - Struct: `TOKEN_ISSUANCE_TEMPLATE` → `$TOKEN_STRUCT_NAME`
   - Decimals: `0u8` → `$TOKEN_DECIMALS`
   - Strings (4 occurrences, in order): `b"TEMPLATE"` → actual values
6. Renames source file: `token_issuance_template.move` → `$TOKEN_MODULE_NAME.move`.
7. Validates no `token_issuance_template` identifier remains (catches incomplete substitution).

**Idempotency:** Running again with the same output directory updates the instance in place (generated files are overwritten; other files, `.env.<network>` and `deployments.md` edits aside, are not touched). This is the intended workflow for updating (e.g., setting icon URL before mainnet). The package is generated in a temporary directory and installed only after every check passed, so a failing run leaves an existing directory byte-identical; the script refuses `/`, `$HOME`, `.` and a git work-tree root unless `FORCE_OUTPUT_DIR=1`. Every value is validated with the rules of `@meddleware/token-issuance-client`'s `assertTokenConfig` and written literally (exact tokens and whole lines, one pass); `tests/generator.test.sh` pins this.

### `scripts/deploy_token.sh` — Full Deployment Pipeline

**Purpose:** Complete end-to-end deployment with no manual steps between Walrus and TreasuryCap transfer.

**Phases:**

1. **Preflight** — Validate env vars, tools, network, image, address formats. The active Sui env, the chain identifier and the CLI major.minor (the `toolchainVersion` in `bytecode/build-info.json`, the one source CI and the artefact share) must match — each a hard failure. Check SUI balance (warning only). Mainnet additionally requires `MAINNET_CONFIRM=1` (a skipped run exits 78).
2. **Walrus Upload** — Upload image to Walrus (50 epochs testnet, 200 mainnet). Parse blob ID and object ID. Prompt user to verify URL.
3. **Generate** — Call `03_create_token.sh` with derived icon URL.
4. **Build & Test** — Run `sui move test` and `sui move build`.
5. **Confirmation** — Print summary, require user type `CONFIRM`.
6. **Publish** — Run `sui client publish --gas-budget 100000000`. Parse the package ID and the objects `init` created (TreasuryCap unless fixed, initial supply Coin, MetadataCap unless frozen).
   - **6a Finalize** — `coin_registry::finalize_registration` promotes the pending `Currency`.
   - **6b Burn UpgradeCap** — asks for its own typed `BURN` confirmation (the publish `CONFIRM` does not cover it), then calls `0x2::package::make_immutable`. Declining keeps the UpgradeCap and prints the command to burn it later. The burn is verified by `object_state`: only a definite "not found" for that object ID counts as consumed; a failed lookup (outage, timeout) or a surviving cap aborts, and `TOKEN_UPGRADE_CAP_BURNED=yes` is recorded only after a verified burn.
7. **Hand over the supply authority** — Transfer the TreasuryCap (if any), the MetadataCap (if the metadata is updatable; OQ2) and the initial supply Coin to the governance multisig after its own typed confirmation (`TRANSFER`; on mainnet the first 10 characters of the address), then re-read the owner. Every ID is saved to `$OUTPUT_DIR/.env.<network>` as soon as it is known (a second run refuses to publish a second coin). Includes recovery instructions if transfer fails (print object ID and manual command).
8. **Summary** — Print all IDs, blob URLs, addresses, and next steps. The UpgradeCap line reports the recorded state (`burned — package is immutable`, or `NOT burned — kept by the deployer` with a warning), never an assumption.

**Error Handling:**

- All phases use `set -euo pipefail`.
- Phases 1–6 abort cleanly on first error (no partial state; after the publish, the recorded `.env.<network>` is the resume point).
- Phase 6b (burn) uses `if !` to print recovery instructions if it fails post-publish.
- Phase 7 (transfer) uses `if !` similarly.
- Phase 5 (confirmation) exits cleanly if user doesn't type exact string.
- `object_state` (found / gone / unknown) is one block, identical in `deploy_token.sh` and `templates/publish.sh`; `tests/generator.test.sh` compares the two. Change both together.

**Flags and Env Vars:**

- Uses `walrus store --context $NETWORK --json` (tested with walrus 1.49.1).
- Uses `jq` recursive descent for balance parsing (works across Sui CLI versions).
- Refuses to run unless the active Sui environment and chain identifier match NETWORK.

### `templates/publish.sh` — per-instance publish (copied to `scripts/publish.sh` in each generated package)

**Purpose:** Publish an already-generated coin instance without re-running the full pipeline.

**Behavior:** Requires the active Sui env to equal the target network (never switches it). Publishes
(test-publish on localnet), then `coin_registry::finalize_registration`, then `set_icon_url` from
`<STRUCT>_ICON_URL`, then — only with `--confirm-immutable` or an interactive `CONFIRM` — burns the
UpgradeCap and verifies it was consumed (a definite "not found"; a lookup that merely failed stops the run, and so does a missing recorded UpgradeCap ID). IDs are saved to `.env.<network>` after each step, so a
re-run resumes rather than republishing. Unknown arguments are rejected.

---

## Repository role and common tasks

In a consuming project `token_issuance_template/` is a template system, not a coin package; a generated package (e.g. `my_token/`) is a
concrete instance committed to the consuming project, one per coin type. Downstream packages hold a hardcoded type dependency on the
generated type (`my_token::mytoken::MYTOKEN`); the type path is fixed at generation and permanent after deployment, so downstream
packages reference the coin by package id and must be updated after deployment. No business logic lives here: minting, burning and
accounting belong to the packages that consume the coin type.

```bash
# full pipeline (Walrus upload, generate, test, build, publish, burn, hand over)
TOKEN_PACKAGE_NAME=mycoin_coin TOKEN_MODULE_NAME=mycoin TOKEN_STRUCT_NAME=MYCOIN TOKEN_SYMBOL="MYCOIN" \
TOKEN_NAME="My Coin" TOKEN_DESCRIPTION="..." TOKEN_DECIMALS="9" TOKEN_ICON_URL="https://..." \
bash scripts/deploy_token.sh
# generation only (the icon is already on Walrus): same variables, then
bash scripts/03_create_token.sh --output-dir mycoin_coin
```

Downstream Move wiring after deployment:

```toml
[addresses]
mycoin = "0x<DEPLOYED_PACKAGE_ID>"
[dependencies]
MyCoin = { local = "../mycoin_coin" }
```

- Change the icon URL before mainnet: regenerate with `03_create_token.sh`, review the diff, commit, then deploy.
- Publish an existing instance to another network: its `scripts/publish.sh`.
- Check a deployment: `sui client object <PACKAGE_ID>` and `sui client objects --address <TREASURY_ADDRESS>`; record the ids in `deployments.md`.
- Failed deployment after the publish: the recorded `.env.<network>` is the resume point; the scripts print the exact manual recovery commands
  (UpgradeCap burn, TreasuryCap / supply transfer with the object id).
- Validate Move syntax, coin registry APIs and package structure against the Sui Knowledge Docs MCP (`sui-docs`) and the framework docs in
  `node_modules/@mysten/sui/docs/`.
- Test generated instances with `sui move test --path my_token --build-env testnet`; they inherit the template's tests by substitution.

## Shipped bytecode (D23)

- `bytecode/token_issuance_template.mv` and `bytecode/build-info.json` ship in the npm package and are
  generated only by `scripts/build-bytecode.sh` (`npm run build:bytecode`). Never edit them by hand.
- Any change to `sources/` must be followed by `npm run build:bytecode` in the same commit; CI
  (`--check`) fails on a mismatch.
- `Move.lock` is committed and pins the framework revision, so the build is reproducible. It also ships
  in the npm package and `03_create_token.sh` copies it into generated packages. Moving to a newer
  framework is deliberate: delete `Move.lock`, rebuild, review the bytecode diff, commit.
- **Package layout contract.** `exports` exposes only `package.json` and `bytecode/*`; consumers read
  `sources/`, `templates/`, `Move.toml`, `Move.lock` and `scripts/` by path from the package directory.
  These paths are the contract (README, "Package layout contract"); changing one is a breaking release.
- `Move.toml` `version` (1.0.0) is copied into every generated package and is not synchronised with the
  npm version; whether it should be is an open question (audit F8 / OQ5). Do not bump it casually: a
  change alters the manifest every generated package starts from.
- Consumers (`@meddleware/token-issuance-client`) read the bytecode and check `build-info.json` instead of
  compiling.

## Commands

```bash
sui move build --build-env testnet --lint --warnings-are-errors   # what CI builds
sui move test --build-env testnet --coverage && sui move coverage summary   # 6 tests; every module must report 100 %
bash scripts/build-bytecode.sh --check          # the shipped bytecode equals a fresh build (run without --check to refresh bytecode/)
bash tests/generator.test.sh                    # 67 generator and deployment-script tests
```

Release: bump `package.json`, push, tag `v<version>`; `npm-publish.yml` re-runs the Move CI on the tagged commit and publishes the template, scripts, bytecode and docs with npm trusted publishing.
Commit messages: one short line, no body, no trailer.

## Gotchas

- **Three version numbers.** `package.json` (the npm release, currently 1.0.14), `Move.toml` (`version = "1.0.0"`, copied into every generated package) and nothing on chain: this package is never published itself.
- **Any edit of the Move source moves `bytecode/build-info.json`**, even a comment: it records `sourceSha256`. The module (`token_issuance_template.mv`) is unchanged by comments, so `moduleSha256` stays; run `bash scripts/build-bytecode.sh` and commit both.
- **The source, `Move.toml`, `templates/*` and `scripts/` are copied into every generated package**, so their comments reach every user. Keep comments generic, never write a capital `X`, letters and another capital `X` in them (the generator treats that shape as a placeholder and fails), and keep lines 1 and 2 of the source and each `const` line exactly as they are (the generator replaces them whole).
- **The `object_state` block is in two files** (`scripts/deploy_token.sh` and `templates/publish.sh`); `tests/generator.test.sh` fails if they differ. Change both.
- **`token-issuance-client` embeds this template**: it generates `src/template/*` from the pinned release of this package (its `check:template`), so a source change here needs a release here and a pin bump there.
- **There is no `mw-audit-gate`**: the package has no npm dependencies; CI runs `npm audit --audit-level=high`.

## Documentation rules (workspace documentation standard, D144)

Every module, struct, function, constant and error code has a `///` doc comment, and line comments say why. `node scripts/check-docs.mjs --report token-issuance-template-sui` (in the workspace repository) is the gate. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Related

- The audit: [`docs/audit/token-issuance-template-sui-audit.md`](docs/audit/token-issuance-template-sui-audit.md); how to propose a change: [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Consumers: `token-issuance-client` (pins this package exactly), and the `docs-site` and `dev-site` (which read `docs/onchain/`).

## Working Rules

### When Using This Package

**Do:**

- Use `deploy_token.sh` for all first-time coin deployments (handles everything end-to-end).
- Use `03_create_token.sh` alone if you already have a Walrus blob URL.
- Test on testnet before mainnet. The package ID will differ, but the process is identical.
- Commit generated token instances (e.g., `my_token/`) to git. They are immutable artifacts.
- Review the diff after regeneration (e.g., icon URL updates) before committing.

**Don't:**

- Manually edit generated coin source code. Regenerate using `03_create_token.sh` instead.
- Deploy the template itself (it's not a coin, just a mold).
- Assume symbol, name or decimals can be changed later; they are locked forever after deployment (description and icon URL only stay editable under the `updatable` metadata policy).
- Change TOKEN_DECIMALS or TOKEN_SYMBOL without understanding the downstream impact (wallets, exchanges, integrations all depend on these being stable).

### Scope-Specific Guidance

**For Sui Move changes:**

- Any change to `token_issuance_template.move` affects all future generated instances.
- Existing deployed instances do not change; they are committed artifacts.
- Changes must maintain the template's compilability and test coverage.
- Do not add dependencies or business logic. Keep the template minimal.

**For script changes:**

- Changes to `03_create_token.sh` affect only future generations.
- Changes to `deploy_token.sh` affect only future deployments.
- Both scripts are part of the template system; they are not generated (they exist only in token_issuance_template/).

**For documentation changes:**

- `README.md` and `docs/IMPLEMENTATION_GUIDE.md` describe the system as a whole.
- They apply to all generated instances and the template itself.
- Keep them in sync with actual script behavior.

---

## Integration Points

### Downstream Move Packages

Generated coins are referenced in Move code via:

```move
use <PACKAGE_ID>::<TOKEN_MODULE_NAME>::<TOKEN_STRUCT_NAME>;
```

Example downstream import:

```move
use my_token::mytoken::MYTOKEN;
```

**Key:** The package ID, module name, and struct name are all determined at generation time. They do not change after deployment.

### Frontend

The generated coin type is typically configured in a frontend's environment files:

```env
VITE_COIN_TYPE=0x<PACKAGE_ID>::<MODULE_NAME>::<STRUCT_NAME>
```

Update after deployment to ensure the frontend uses the correct coin type.

### Walrus Blob Lifetime

The icon URL (from Phase 2 of deploy_token.sh) is fixed on-chain under the `frozen` metadata policy (otherwise only the `MetadataCap` holder can change it). Either way the blob must stay alive; off-chain lifetime management:

- Blob object ID is printed in Phase 2 and Phase 8 summaries.
- Before expiry, call `walrus extend --blob-obj-id <BLOB_OBJECT_ID> --epochs-extended 200 --context mainnet`.
- For testnet: extend before < 10 epochs remain; for mainnet: before < 50 epochs remain.

---

## Testing and Verification

### Unit Tests (Inline in template)

```bash
sui move test --build-env testnet --path .
```

Six tests (they exercise `init_with`, which takes the supply and metadata policy as arguments):

1. `constants_are_applied` — checks whatever constants the package was generated with against the registry's `Currency` (`is_supply_fixed`, `is_metadata_cap_deleted`, `total_supply`).
2. `mintable_supply_keeps_the_treasury_cap` — a mintable coin keeps its `TreasuryCap` (the mint already counted in the supply).
3. `mintable_without_initial_supply_mints_nothing` — no initial supply, nothing minted.
4. `frozen_metadata_deletes_the_metadata_cap` — frozen metadata leaves no `MetadataCap`, recorded in the registry.
5. `mintable_and_updatable_hands_both_caps_to_the_sender` — both capabilities go to the publisher.
6. `fixed_supply_requires_an_initial_mint` — the framework's `EEmptySupply` abort.

All generated instances inherit these tests via substitution. The shell tests are separate:
`bash tests/generator.test.sh` (generator rules, carried `Move.lock`, and the burn reporting of
`deploy_token.sh` / `publish.sh` against a stub `sui` that answers found / not found / transient failure).

### Integration Testing

The `deploy_token.sh` pipeline includes `sui move test` and `sui move build` as Phase 4. These verify the generated instance:

1. Compiles without errors.
2. All tests pass.
3. Tests include the inherited unit tests from the template.

### Manual Verification

After on-chain deployment:

```bash
# Check package on-chain
sui client object <PACKAGE_ID>

# Verify metadata (symbol, name, decimals, icon)
sui client object <METADATA_OBJECT_ID>

# Check TreasuryCap at treasury address
sui client objects --address <TREASURY_ADDRESS> | grep TreasuryCap

# Check icon URL resolves
curl -I <BLOB_URL>  # Should return 200
```

**Record all artefact IDs in `deployments.md`** at the generated token package root for future reference and blob lifetime monitoring.

---

## Safe Defaults

If a design choice is ambiguous:

1. **Prefer immutability.** When in doubt, lock it down.
2. **Prefer minimal scope.** Keep the coin package simple. All business logic goes downstream.
3. **Prefer explicit error handling.** Recovery instructions (UpgradeCap burn, TreasuryCap transfer) print exact commands for manual recovery.
4. **Prefer offline validation.** `deploy_token.sh` requires explicit confirmation (type `CONFIRM`) before publishing, and a separate `BURN` before making the package immutable.

---

## References

- **README.md** — Feature overview, quick start, architecture, troubleshooting.
- **deployments.md** — Post-deployment artefact recording and blob lifetime tracking. Lives in each generated token package root (e.g., `my_token/deployments.md`); sourced from `templates/deployments.md`.
- **docs/IMPLEMENTATION_GUIDE.md** — Deployment workflows (testnet, mainnet), decision tree, common mistakes, best practices.
- **Sui Move Docs** — Official Sui documentation for coin registry and framework APIs.
