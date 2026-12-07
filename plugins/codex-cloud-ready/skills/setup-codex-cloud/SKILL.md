---
name: setup-codex-cloud
description: Generate repository-owned setup and test instructions for Codex Cloud and GitHub @codex fixes. Detect runtimes, lockfiles, package managers, and validation scripts; create repeatable .codex/cloud setup and maintenance scripts; and add bounded Codex Cloud guidance to AGENTS.md. Use when the user says setup Codex Cloud, make @codex fixes work, configure a cloud environment, bootstrap a repository for Codex, or audit cloud readiness.
---

# Setup Codex Cloud

Generate local setup and check files for Codex Cloud. This skill only writes
repository files; it does not configure hosted environments or verify GitHub
PR fixes.

## Safety boundary

- Never write secrets, tokens, private keys, credentials, or literal environment-variable values into the repository.
- Only create or update the four files below, and preserve all text outside the managed `Codex Cloud` block in `AGENTS.md`.
- Do not overwrite overlapping uncommitted changes in a dirty worktree; show the intended diff first.
- Do not create a hosted Codex environment or change GitHub permissions.

## Run locally

1. Confirm the target repository root, branch, HEAD, and worktree status.
2. Set `repo` to the target repository's absolute path and `skill` to this
   skill directory's absolute path, then preview the plan (writes nothing):

   ```bash
   python3 "$skill/scripts/prepare_cloud_repo.py" --repo "$repo" --plan
   ```

3. Check `warnings` and `requires_manual_review`, and report any missing
   install or check commands.
4. Once approved, apply the plan and inspect the diff:

   ```bash
   python3 "$skill/scripts/prepare_cloud_repo.py" --repo "$repo" --apply
   ```

5. Run `$verify-codex-cloud` or its read-only checker and report its `PASS`,
   `FAIL`, or `BLOCKED` verdict:

   ```bash
   python3 "$skill/../verify-codex-cloud/scripts/verify_cloud_repo.py" --repo "$repo" --json
   ```

## Files it writes

- `.codex/cloud/setup.sh`: installs project dependencies.
- `.codex/cloud/maintenance.sh`: refreshes dependencies when a cached container resumes.
- `.codex/cloud/environment.json`: detected runtimes, install and check commands, and warnings.
- `AGENTS.md`: managed `Codex Cloud` block with setup and check instructions.

## Hosted handoff

A local `PASS` does not verify Codex Cloud execution. See
[the hosted handoff guide](references/cloud-behavior.md) for what to test in a
hosted pilot.
