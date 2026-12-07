# Hosted handoff

The setup skill only prepares files in Git. To wire them up in Codex Cloud:

1. Use OpenAI's [Codex Cloud (Legacy) guide](https://learn.chatgpt.com/docs/environments/cloud-environment) to configure the environment for the GitHub integration.
2. Run `bash .codex/cloud/setup.sh` for initial installs and, if needed, `bash .codex/cloud/maintenance.sh` when a cached container resumes. Keep both scripts safe to rerun and store secrets in hosted settings, not in Git.
3. Use OpenAI's [GitHub review guide](https://learn.chatgpt.com/docs/third-party/github) to request or enable reviews.

## Verify in a hosted pilot

The local checker does not run installs, tests, or GitHub actions, and a working review does not prove Codex can push fixes. Test on a real PR that:

- dependency access, `setup.sh`, `maintenance.sh`, and project checks succeed in the hosted environment;
- if you use comment-triggered fixes, a PR comment starts a task and Codex pushes back to the branch.
