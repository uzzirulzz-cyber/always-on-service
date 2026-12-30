# PlayBeat portfolio CI onboarding

This repository hosts the shared reusable workflow at:

`.github/workflows/portfolio-reusable-ci.yml`

## Add a new owned repository

Create `.github/workflows/portfolio-ci.yml` in the new repository:

```yaml
name: Portfolio CI

on:
  push:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  portfolio-ci:
    uses: uzzirulzz-cyber/always-on-service/.github/workflows/portfolio-reusable-ci-v4.yml@1fa66a5f51f5cf6a76f058a09f7d0fbbddf70b18
    with:
      timeout_minutes: 30
```

The workflow uses a fresh GitHub-hosted Ubuntu runner, checks out the caller repository without persisting credentials, detects supported language manifests, runs available test commands, and uploads logs plus commit/run metadata as a 90-day artifact.

## Security and evidence rules

- The reusable job has read-only repository permissions and receives no application secrets.
- Do not add secrets to this workflow or pass secrets to the reusable workflow.
- Repositories containing potentially harmful or untrusted code should use manual dispatch only until reviewed.
- A green workflow is not proof that tests ran. Review the job steps and evidence artifact; repositories without a configured test command are reported as such.
- Preserve the workflow run URL, commit SHA, and artifact for each baseline and post-fix execution.
- To refresh the reusable workflow, update its pinned commit SHA in this file and in each caller workflow.

## Scope

This is a reusable CI foundation. It does not automatically discover or modify repositories created in the future. A newly created repository must receive the caller workflow above (or be created from a repository template that includes it).
