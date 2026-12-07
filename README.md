# Codex Cloud Ready

A Codex plugin that generates and checks version-controlled setup scripts for Codex Cloud.

For GitHub repository maintainers who want Codex to know how to install dependencies and which checks to run. Requires Git, Python 3, a [Codex CLI with plugin support](https://developers.openai.com/codex/cli/reference#codex-plugin), and Codex access to run the skills.

## Quickstart

Clone and install the plugin:

```bash
git clone https://github.com/jtcchan/codex-cloud-ready.git
cd codex-cloud-ready
codex plugin marketplace add "$PWD"
codex plugin add codex-cloud-ready@codex-cloud-ready
```

Start a new Codex session in the **target repository** (not this checkout) and ask:

```text
Use $setup-codex-cloud to preview the setup for this repository. Flag anything
you couldn't infer. After I approve the plan, apply it, show me the diff, and
run $verify-codex-cloud.
```

Review the diff before committing. `$setup-codex-cloud` writes `.codex/cloud/setup.sh`, `.codex/cloud/maintenance.sh`, `.codex/cloud/environment.json`, and a managed block in `AGENTS.md`. `$verify-codex-cloud` checks those files statically by default, without running installs or tests. To run the scripts without a Codex session, see the [setup skill](plugins/codex-cloud-ready/skills/setup-codex-cloud/SKILL.md).

## Good at / not good at

- **Good at:** Generating repeatable setup scripts and an `AGENTS.md` block from lockfiles (Node, Python, Ruby, Rust, Go, PHP), plus install commands from Python `requirements.txt` and common checks (Node `lint`/`typecheck`/`test`/`build`, `go test`, `cargo test`).
- **Not good at:** Repos without lockfiles, custom build setups, or test commands outside Node, Go, and Rust. Uncovered manifests are flagged for manual review instead of guessed. Python `requirements.txt` is not a lockfile: an unpinned file still generates `python -m pip install -r requirements.txt` with no warning, so pin versions yourself for repeatable installs.
- **Not covered:** Creating a hosted environment, setting secrets or GitHub app write permissions, enabling reviews, or proving that a remediation trigger starts a fix and pushes back.

For hosted setup and GitHub reviews, follow OpenAI's [legacy environment guide](https://learn.chatgpt.com/docs/environments/cloud-environment) and [GitHub review guide](https://learn.chatgpt.com/docs/third-party/github). Keep secret values in hosted settings, not in Git, and test on a real PR before relying on it.

## Run tests

From this checkout (no Codex account or cloud environment needed):

```bash
python3 -m unittest discover -s plugins/codex-cloud-ready/tests -v
```

## License

[MIT](LICENSE)
