---
name: setup-codex-cloud
description: Generate repository-owned setup and test instructions for Codex Cloud and GitHub @codex fixes. Detect runtimes, lockfiles, package managers, and validation scripts; create repeatable .codex/cloud setup and maintenance scripts; and add bounded Codex Cloud guidance to AGENTS.md. Use when the user says setup Codex Cloud, make @codex fixes work, configure a cloud environment, bootstrap a repository for Codex, or audit cloud readiness.
---

# Setup Codex Cloud

Generate repository files that tell Codex how to install dependencies and which
checks to run. This skill prepares those files locally. It does not configure
the hosted environment or verify GitHub pull request fixes.

## Safety boundary

- Never write secrets, tokens, private keys, host credentials, or literal environment-variable values into the repository.
- Only create or update the files listed below. Preserve text outside the managed `Codex Cloud` block in `AGENTS.md`.
- Treat a dirty worktree as user-owned. Show the intended diff and do not overwrite overlapping changes.
- Do not create a hosted Codex environment or change GitHub permissions. Those are account-level actions and require explicit user action.

## Run locally

1. Confirm the exact repository root, branch, HEAD, and worktree status.
2. Set `repo` to the target repository's absolute path and `skill` to this
   skill directory's absolute path. Preview the plan without writing files:

   ```bash
   python3 "$skill/scripts/prepare_cloud_repo.py" --repo "$repo" --plan
   ```

3. Review `warnings` and `requires_manual_review`. If the repository doesn't
   show how to install dependencies or run a check, report what's missing.
4. Apply the plan once it is ready, then inspect the diff:

   ```bash
   python3 "$skill/scripts/prepare_cloud_repo.py" --repo "$repo" --apply
   ```

5. Run the separate `$verify-codex-cloud` skill or its local checker:

   ```bash
   python3 "$skill/../verify-codex-cloud/scripts/verify_cloud_repo.py" --repo "$repo" --json
   ```

   The checker is read-only. Report its `PASS`, `FAIL`, or `BLOCKED` verdict.

## Files it writes

- `.codex/cloud/setup.sh`: installs project dependencies.
- `.codex/cloud/maintenance.sh`: refreshes dependencies when a cached container resumes.
- `.codex/cloud/environment.json`: lists detected runtimes, install and check commands, and any warnings.
- `AGENTS.md`: contains a managed block with setup and check instructions.

## Hosted handoff

A local pass does not mean the files run in Codex Cloud. Use
[the hosted handoff guide](references/cloud-behavior.md) to identify what a
pilot still needs to check.
