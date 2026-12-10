# Changelog

All notable changes to `@meddleware/token-issuance-template-sui` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- Spelling (D117, FU-0064): The package `author` reads `Meddleware` (it read `MeddleWare`).

## [1.0.16] - 2026-12-06

### Changed

- CI and the documentation move to Sui CLI 1.85.2 (`config/toolchain.env` in the workspace is the one source), and CI also builds against the mainnet framework (`--build-env mainnet`). `use sui::coin::TreasuryCap` is now `#[test_only]` (Sui 1.85 flags it unused: only the tests name the type). The compiled module is byte-identical (`moduleSha256` da2cea81…); `bytecode/build-info.json` records toolchain 1.85.2 and the new source hash. `Move.lock` stays testnet-only: the generator substitutes the root package's pin, and a `[pinned.mainnet.…]` entry makes it refuse (so the mainnet CI build never commits its lock).

## [1.0.15] - 2026-11-27

### Changed

- Documentation: every file is annotated line by line and has a header (every declaration of the Move source and of the scripts has a doc comment); `CONTRIBUTING.md` added; README Development section; CLAUDE.md Commands, Gotchas and Related; the scripts' usage lines name `01_preflight.sh` and `02_upload_image.sh` (they named the files before their numbering).
- The shipped bytecode is unchanged (same module hash); only the recorded source hash moved, because the source gained comments.

## [1.0.14] - 2026-11-08

### Fixed

- The generated package guides (CLAUDE.md, AGENTS.md) list the name among the fields the `MetadataCap` holder can change.

## [1.0.13] - 2026-11-08

### Fixed

- Documentation and source comments said the coin name is permanent. The Sui coin registry lets the `MetadataCap` holder change the name (`coin_registry::set_name`), description and icon URL until the cap is deleted; only the symbol and decimals are permanent. The shipped bytecode is unchanged (same hash); only its recorded source hash moved.

## [1.0.12] - 2026-11-07

### Changed

- The on-chain overview no longer mentions the command-line pipeline or an "operator fee" (user-facing); the command-line paths moved to the developer guide.
