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
- Treat a dirty worktree as user-owned: show the intended diff first and do not overwrite overlapping uncommitted changes.
- Do not create a hosted Codex environment or change GitHub permissions; those are user-owned account actions.
- Only infer install or check commands from direct repository evidence; leave unsupported commands unfilled rather than inventing them.

## Run locally

1. Confirm the target repository root, branch, HEAD, and worktree status.
2. Set `repo` to the target repository's absolute path and `skill` to this
   skill directory's absolute path, then preview the plan (writes nothing):

   ```bash
   python3 "$skill/scripts/prepare_cloud_repo.py" --repo "$repo" --plan
   ```

3. Review `warnings` and `requires_manual_review`. Inferred install and check
   commands require repository evidence; if the repository lacks evidence for a
   command, leave it unfilled rather than inventing one and report what is
   missing.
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
- `.codex/cloud/environment.json`: detected runtimes, install and check commands, and warnings (names only, never secret values).
- `AGENTS.md`: managed `Codex Cloud` block with setup and check instructions.

## Hosted handoff

A local `PASS` does not verify Codex Cloud execution. After local verification
passes, give the user the account-level setup and pilot checklist in
[the hosted handoff guide](references/cloud-behavior.md).
