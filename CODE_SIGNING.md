# Code signing policy

**Status: LBF Tools are not signed yet.** We plan to apply to the SignPath Foundation for free signing.
The rest of this page applies once it is approved, and the programs will then carry this note:

> Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

## What is signed

Only programs and Explorer extensions built from the source code in the [LBF-Tools](https://github.com/LBF-Tools) repositories
named `lbf-*`, by GitHub Actions on GitHub-hosted runners, from a version tag. Nothing is signed from a private computer.

## Roles

- Committers: [msynk](https://github.com/msynk) and [msynkai](https://github.com/msynkai), the account of the maintainer's AI
  coding assistant
- Reviewer of contributions from others: [msynk](https://github.com/msynk)
- Approver of every signing request: [msynk](https://github.com/msynk)

Everyone with a role uses multi-factor authentication for GitHub and SignPath. Every release is approved by hand.

## Privacy

These programs will not transfer any information to other networked systems unless specifically requested by the user or the
person installing or operating them. Details: [privacy statement](PRIVACY.md).

LBF Mail connects to the mail servers you set up. Their providers' privacy policies apply, for example those of
[Google](https://policies.google.com/privacy) and [Microsoft](https://privacy.microsoft.com/privacystatement).

## Reporting a problem

If a signed file looks wrong or harmful, report it as described in the [security policy](SECURITY.md).
