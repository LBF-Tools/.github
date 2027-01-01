# Contributing to LBF Tools

Thanks for helping! LBF Tools are small, fast, native Windows programs written in Rust.

## Ground rules

1. **Budgets are features.** Every tool has `budgets.toml` (start time, idle memory, exe size). A change that breaks a budget needs a very good reason.
2. **No telemetry, no network by default, no AI, no accounts.**
3. **Every user-visible string goes through Fluent** (`i18n/en/*.ftl` and `i18n/fa/*.ftl`). Persian (RTL) must stay correct: check the mirrored layout.
4. **Destructive actions need a preview and an undo/backup.**
5. **Accessibility:** keyboard-only use and Narrator must work.

## Building

```powershell
# Clone the SDK next to the tool (until lbf-sdk is on crates.io)
git clone https://github.com/LBF-Tools/lbf-sdk
git clone https://github.com/LBF-Tools/lbf-hash
cd lbf-hash
git -C ../lbf-sdk checkout (Get-Content lbf-sdk.rev)   # the version this tool is built with
cargo build --release
```

Needs Rust (see `rust-toolchain.toml`) and the MSVC build tools (Visual Studio Build Tools with the C++ workload and Windows SDK).

## Pull requests

- Keep PRs focused; describe the user-visible change.
- Run `cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`.
- New dependencies: explain size, maintenance status and license (MIT-compatible only; see `deny.toml`).
- By contributing you agree your work is licensed under the MIT license (inbound = outbound). No CLA.

## Proposing a new tool

Open an issue with the **Tool proposal** template: what it replaces/adds, evidence of demand, incumbents and their weaknesses, and which SDK crates it reuses.
