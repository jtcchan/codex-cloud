# Hosted handoff

This skill only prepares repository files in Git. It cannot create a hosted
environment, set account secrets, or change GitHub app permissions. After local
verification passes, the user completes the remaining account-level setup:

1. **Select the repository environment:** Follow OpenAI's
   [Codex Cloud (Legacy) guide](https://learn.chatgpt.com/docs/environments/cloud-environment)
   to create or select a hosted environment for this repository.
2. **Container image:** Use the default universal image unless the repository
   needs a custom container.
3. **Cache-independent setup:** Configure `bash .codex/cloud/setup.sh` for
   initial installs and, if needed, `bash .codex/cloud/maintenance.sh` when a
   cached container resumes. Codex Cloud may resume a cached container, so keep
   both scripts idempotent and safe on both a fresh container and a resumed
   one; do not rely on cache lifetime for correctness.
4. **Secrets:** Store credential values in the hosted environment's secret
   store, never in Git.
5. **GitHub reviews and write access:** Follow OpenAI's
   [GitHub review guide](https://learn.chatgpt.com/docs/third-party/github) to
   request or enable PR reviews. That guide covers reviews, not pushback; if
   you expect Codex to push fixes to a branch, ensure the Codex GitHub app has
   write access to the repository.

## Verify in a hosted pilot

The local checker verifies only the repository contract; it does not run
installs, tests, or GitHub actions, and a working PR review does not prove
Codex can push fixes. Before relying on hosted runs, test on a representative
PR that:

- dependency access, `setup.sh`, `maintenance.sh`, and project checks succeed
  in the selected hosted environment on both a fresh and a resumed container;
- if your GitHub workflow uses comment-triggered remediation (for example,
  replying with `@codex fix` on an actionable review comment, if supported by
  your integration—not a plain conversational PR comment), that trigger starts
  a Codex Cloud task and Codex can push the fix back to the branch.
