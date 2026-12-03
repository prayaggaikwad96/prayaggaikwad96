# Profile Repository Branch Protection — 3 December 2026

Repository: [prayaggaikwad96/prayaggaikwad96](https://github.com/prayaggaikwad96/prayaggaikwad96)

## Verified live state

| Item | Observed result |
| --- | --- |
| Default branch | `main` |
| Current `main` SHA | `d8590d68b7e22363d6aa520e6a05e793ef77bee7` |
| `main` branch protected flag | `true` |
| Repository rulesets | None returned |
| Detailed classic branch-protection settings | Not readable through the connected integration (HTTP 403) |
| Checked-in CI workflows | None |
| Pull request #1 | Merged; security-policy hardening |

The repository's three Markdown files are the profile README, this policy, and the repository-specific security policy. The profile repository does not contain a checked-in GitHub Actions workflow, so no required CI status checks should be invented.

## Branch inventory

| Branch | Purpose from its name | Branch API protected flag |
| --- | --- | --- |
| `main` | Default profile branch | `true` |
| `codex/repository-health-20261106-profile` | Historical profile maintenance branch | `false` |
| `security-policy-hardening-20261126` | Security-policy update branch; PR #1 merged | `false` |

The two non-primary branches are not protected. Preserve them until their unique commits and current usefulness have been reviewed; do not delete them only to reduce the branch count.

## Recommended policy

- Keep `main` protected and verify its effective settings in GitHub Settings.
- Require pull requests before changes to `main` where practical.
- Require review-conversation resolution.
- Block force pushes and branch deletion.
- Restrict bypass to documented emergencies and include administrators in protection where available.
- Do not require CI checks until a workflow exists and emits stable checks for every relevant PR.
- Request independent review when another qualified reviewer is available; do not treat the PR author's own comments as approval.

The `protected=true` branch flag is evidence that GitHub reports the branch as protected, but it does not expose the precise configured controls. The rulesets endpoint returned no rulesets. This connection could not read the detailed classic branch-protection configuration, so the exact review, status-check, administrator, bypass, force-push, and deletion settings must be verified in the repository Settings UI.

## Verify settings

Open **Settings → Branches** and **Settings → Rules → Rulesets** for this repository. Confirm the effective protections on `main`, including pull-request requirements, conversation resolution, force-push/deletion restrictions, administrator enforcement, and bypass actors. Re-fetch the branch state after any change.

This document records the remote state observed on 3 December 2026. It does not itself enable or modify branch protection.
