# Hosted handoff

The setup skill prepares files in Git. Use OpenAI's
[Codex Cloud (Legacy) guide](https://learn.chatgpt.com/docs/environments/cloud-environment)
to configure the environment used by the GitHub integration. Set up the hosted
environment to run `bash .codex/cloud/setup.sh` for initial installs and, if
needed, `bash .codex/cloud/maintenance.sh` when a cached container resumes.
Make both scripts safe to rerun. Keep credential values in hosted settings,
not in Git.

OpenAI's [GitHub review guide](https://learn.chatgpt.com/docs/third-party/github)
documents how to request or enable reviews. A successful review is not proof
that a comment can trigger a fix or that Codex can push to the branch.

Use a hosted pilot to check dependency access, setup, maintenance, and project
checks in the intended environment. If you want comment-triggered fixes, also
confirm that a comment on a representative pull request starts a task and
that Codex can write back to the branch. The local checker does not exercise
those steps.
