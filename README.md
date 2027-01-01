# LBF-Tools/.github

Organisation-wide defaults for all LBF Tools repositories:

- `profile/README.md` — the organisation profile page.
- Community health files inherited by every repo that doesn't define its own:
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `PRIVACY.md`, `CODE_SIGNING.md`,
  issue templates and the pull-request template.
- **Reusable workflows** (`.github/workflows/`), called by each tool repo:
  - `rust-tool-ci.yml` — fmt, clippy, tests, cargo-deny, x64 + ARM64 release builds, budget check.
    Built with the lbf-sdk commit in the tool's `lbf-sdk.rev`.
  - `rust-tool-release.yml` — tag → build → package → checksums → GitHub Release (→ winget PR).

Pin callers to a tag: `uses: LBF-Tools/.github/.github/workflows/rust-tool-ci.yml@v1`.
