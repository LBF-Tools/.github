# Releasing a tool

1. In the tool's repo, set the version in `Cargo.toml`, run `cargo build` (updates `Cargo.lock`) and date the entry in
   `CHANGELOG.md`. For a preview, use a suffix: `0.1.0-preview.1`.
   If the tool needs a newer lbf-sdk, push that first and name its commit:
   `git -C ../lbf-sdk rev-parse HEAD | Set-Content -Encoding ascii lbf-sdk.rev`. CI and releases are built with exactly this
   commit, which has to be on the main branch of lbf-sdk.
2. **Rehearse:** *Actions → release → Run workflow*. It runs everything except the release itself; the packages are
   attached to the run.
3. Push a tag with the same version: `git tag v0.1.0 && git push origin v0.1.0`. A tag that does not match
   `Cargo.toml` is refused.

The workflow then runs the full CI (format, clippy, tests, licences, x64 and ARM64 builds, performance budgets) and
creates a GitHub Release with, for each platform:

| File | Content |
|---|---|
| `lbf<tool>-<version>-<arch>.zip` | The program, `LICENSE`, `README.txt`, `THIRD-PARTY-NOTICES.txt` |
| `lbf<tool>-<version>-<arch>-symbols.zip` | Debug symbols (PDB), for crash reports |
| `SHA256SUMS` | Checksums of all of them |

Versions with a suffix become pre-releases and are not sent to winget.

- **Packages locally:** `./scripts/dist.ps1` (needs `lbf-sdk` next to the tool's repo; the shared script is
  `lbf-sdk/scripts/dist.ps1`).
- **Notices** are collected from the crates linked into the program by `lbf-bench notices`. It fails when a licence text
  is missing.
- **winget:** the first version of each tool is submitted by hand (`wingetcreate new <zip URLs>`). Later ones are sent by
  the workflow when the organisation has a `WINGET_TOKEN` secret.
- **Release notes** written by hand keep the link to the [code signing policy](../CODE_SIGNING.md).
- **Signing:** not yet. SignPath Foundation needs a published release first; the workflow marks where the step goes.
