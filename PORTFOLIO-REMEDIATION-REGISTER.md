# PlayBeat Portfolio CI — Remediation Register

**Last updated:** 2026-12-30  
**Central repository:** `uzzirulzz-cyber/always-on-service`

## Shared infrastructure

- Reusable CI workflows are hosted in this repository.
- The current onboarding template references `portfolio-reusable-ci-v4.yml` pinned to commit `1fa66a5f51f5cf6a76f058a09f7d0fbbddf70b18`. v4 uses a read-only token for a direct no-submodule fetch, avoiding malformed `.gitmodules` checkout failures.
- Runtime detection covers Node.js, Python, Go, Rust, .NET, Java and PHP.
- Node.js uses Node 24 in v3.
- Jobs run on ephemeral GitHub-hosted Ubuntu runners with read-only repository permissions and no application secrets.
- Each run records repository/ref/commit/run metadata and uploads logs as a 90-day artifact.
- New repositories must add the caller workflow documented in `PORTFOLIO-CI-ONBOARDING.md`. Automatic onboarding of future private repositories is not enabled; it requires a GitHub App or equivalent credential with cross-repository write permission.

## Portfolio coverage

- GitHub account repository search returned **366 repositories** across four result pages.
- The shared caller workflow was attempted across the current repository set. Existing files at the same workflow path were not overwritten.
- GitHub code search currently verifies **101 references** to the reusable workflow. Private or unindexed repositories and pre-existing workflow-file conflicts require a final per-repository audit before claiming 100% verified coverage.
- `Stalkerware-Hidden-Tracking-Malware` is configured for manual dispatch only; automated push/PR test execution is disabled for that repository.

## Verified passing test suites

| Repository | Verified result | Run |
|---|---:|---|
| `playbeat-enterprise-platformsaas` | 235 passed | https://github.com/uzzirulzz-cyber/playbeat-enterprise-platformsaas/actions/runs/52680573847 |
| `salefuel` | 5 passed | https://github.com/uzzirulzz-cyber/salefuel/actions/runs/52680578567 |
| `luxury-atlas` | 37 passed | https://github.com/uzzirulzz-cyber/luxury-atlas/actions/runs/52680582941 |
| `playbeat-automotive` | 50 passed | https://github.com/uzzirulzz-cyber/playbeat-automotive/actions/runs/52683389403 |
| `typechk` | 22 passed | https://github.com/uzzirulzz-cyber/typechk/actions/runs/52681489129 |
| `pcrmbeat` | 52 passed | https://github.com/uzzirulzz-cyber/pcrmbeat/actions/runs/52681404364 |
| `playbeatplanet31aa` | 144 passed | https://github.com/uzzirulzz-cyber/playbeatplanet31aa/actions/runs/52681546766 |
| `fullmodified` | 52 passed | https://github.com/uzzirulzz-cyber/fullmodified/actions/runs/52681900633 |
| `crmbusiness` | 144 passed | https://github.com/uzzirulzz-cyber/crmbusiness/actions/runs/52680419773 |
| `clickshop` | 21 passed | https://github.com/uzzirulzz-cyber/clickshop/actions/runs/52683408392 |
| `Automatedsalesleadrevenue` | 1,154 passed | https://github.com/uzzirulzz-cyber/Automatedsalesleadrevenue/actions/runs/52683400881 |
| `mobitechnology` | 549 passed | https://github.com/uzzirulzz-cyber/mobitechnology/actions/runs/52683413618 |

**Total verified passing tests: 2,465 across 12 repositories.**

## Remediation applied

- `playbeat-automotive`: corrected Vitest mock construction and removed create-time defaults from partial update validation. PR #3 was merged after the rerun passed 50/50 tests.
- `playbeat-crm-platform`: aligned Nodemailer with the NextAuth v4 peer dependency. PR #3 was merged; dependency installation passes. This repository has no configured test script, so no application tests were run.
- `playbeat-digital-live`: CI passes while skipping the AdSense integration probe when its external service-account credential file is not mounted. Do not treat that skipped external probe as verified.
- `kh140`: CI passes, but no test files were detected; the configured test script was skipped.

## Remaining technical blockers

1. `digitalworld`: `npm ci` fails because required packages are missing from the committed lockfile. A temporary branch `ci/regenerate-npm-lockfile` is running `npm install --package-lock-only` and uploading the regenerated lockfile as an artifact; verification is pending.
2. `automotive-marketplace-IIfg`: `npm ci` fails because platform-specific packages are missing from the committed lockfile.
3. `playbeat-new-b`: v4 direct fetch now checks out the repository successfully without submodules. The backend Jest command found zero tests and exited non-zero; PR #2 adds `--passWithNoTests` so the frontend suite can continue. The PR rerun is pending.
4. Existing workflow files that prevented a same-path create operation still need inspection and safe integration where they do not already call the shared workflow.

## Evidence policy

A green workflow is not automatically proof that tests ran. Review the test step and uploaded artifact. Repositories with no test files, no test script, or missing external credentials must be reported as skipped or partially verified—not as test-passed.
