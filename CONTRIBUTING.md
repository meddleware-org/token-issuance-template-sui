# Contributing to @meddleware/token-issuance-template-sui

Thank you for looking. @meddleware/token-issuance-template-sui is part of [Meddleware](https://meddleware.co.uk): open tools you can use, take everything when you leave,
and run yourself. This file says how to build it, test it and propose a change.

## Build and test

```bash
sui move build --build-env testnet --lint --warnings-are-errors   # the template, with the Move linter on; a warning fails it
sui move test --build-env testnet                                  # 6 inline unit tests of the coin's `init` (CI also requires 100 % module coverage: add --coverage)
bash scripts/build-bytecode.sh --check                             # the shipped bytecode must equal a fresh build (after ANY source edit, comments included: bash scripts/build-bytecode.sh, and commit bytecode/)
bash tests/generator.test.sh                                       # 67 behaviour tests of the generator and the deployment scripts, against a stub `sui` and `walrus`
shellcheck -x -P SCRIPTDIR scripts/*.sh templates/*.sh && shellcheck -S warning tests/*.sh   # the lint CI runs on the shell
npm audit --audit-level=high                                       # the dependency check CI runs (the package has no dependencies today)
```

CI runs the same commands on every push and pull request (`.github/workflows/`). A change is ready when they all pass locally.

## Proposing a change

1. Open an issue first for anything larger than a fix, so the design can be agreed before the work.
2. Keep a change to one purpose. Write a short subject line in the imperative ("Fix the relay timeout"), and say why in the pull request.
3. Add or update tests with the behaviour they cover. A bug fix comes with a test that failed before it.
4. Add a line to `CHANGELOG.md` under `Unreleased`.
5. Security problems go to the address in [`SECURITY.md`](SECURITY.md), never to a public issue.

## House rules

- **Licence.** Everything here is [0BSD](LICENSE). By contributing you agree your contribution is released under it.
- **Versions.** Until the platform's mainnet launch, every release is a patch bump, breaking changes included; the changelog says what broke.
- **No secrets, no personal data** in code, tests, fixtures, comments or commit messages.
- **Privacy.** Nothing is stored in a visitor's browser before they act, and nothing is sent to a host the project does not document. No telemetry, analytics or tracking.
- **Open standards.** Where a standard exists and fits, use it; the standards inventory in [the audit](docs/audit/token-issuance-template-sui-audit.md) (B.RFC-1) lists the ones this project speaks.

## Documentation

Every file explains itself, line by line where the code is not self-evident:

- a header on every file saying what it is for;
- a doc comment on every declaration (TSDoc, `///` in Rust and Move, Go doc comments), private ones included;
- comments that say **why**, cite the decision, issue or standard behind a choice, and are updated with the code;
- no `TODO` or `FIXME` without an issue or follow-up reference on the same line;
- every command a document shows has been run, and every link resolves.
