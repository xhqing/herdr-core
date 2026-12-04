# Contributing

Report bugs and request features in [issues](https://github.com/herdrdev/herdr-core/issues). Discuss bigger changes there before writing a PR. Keep PRs small and add tests for behavior changes.

Core is an agent-neutral terminal runtime, not a multiplexer. We don't add per-agent integrations or hooks. Agent status comes only from OSC 7501; see [core's status docs](schema/README.md#status). Agent-specific status support belongs in the program or its integration, not core.

## Setup

Install Rust (CI pins 1.95.0), Zig 0.16.0, [just](https://just.systems/), and a C linker/toolchain for your OS. On Windows, use the MSVC toolchain and Git for Windows' `sh`.

```sh
rustup component add rustfmt clippy
cargo install cargo-deny --locked
git submodule update --init --depth 1
```

On Linux and macOS, also install the target used to type-check Windows code:

```sh
rustup target add x86_64-pc-windows-msvc
```

## Checks

```sh
cargo build --locked -p herdr-core
just check
just docs-check
```

`just check` runs formatting, cargo-deny, clippy, and the full test suite. `cargo test --locked` runs just the tests. On Windows, use `just test` to fetch the pinned ConPTY before testing. Tests use isolated sessions; don't point them at a running core.

Keep OS-specific code behind `platform/` and its shared interface, without `cfg` branches in shared code. See [AGENTS.md](AGENTS.md) for the project rules.

After changing dependencies, run `just notices` (Unix; needs `jq`) and review the generated licenses. Keep the [non-Cargo notices](distribution/notices/README.md) current too. `hc --licenses` and every release archive carry these texts.

PRs target `master`. Only the maintainer publishes releases.
At release time, write what users will notice in CHANGELOG.md under the version being released.

## Contributing to this fork (xhqing/herdr-core)

This repository is a fork of [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core). The upstream rules above keep applying to the runtime and its releases.

Your contribution stays yours: submitting a pull request does not transfer your copyright to this project or its maintainers. By contributing, you agree that your contribution is licensed under this project's license (Apache-2.0, inherited from upstream), so the project can use, modify and redistribute it.

Team workflow: work on a branch (`feat/` / `fix/` / `chore/`) and open a PR to `master`; CI (`ci-ok`) must pass and branch protection requires an up-to-date branch. Do not push to `master` directly. See `.pi/APPEND_SYSTEM.md` for team session rules.
