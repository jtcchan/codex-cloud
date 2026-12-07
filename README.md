# Codex Cloud Ready

Generate and check version-controlled setup scripts for repositories that run in Codex Cloud.

Use it if you maintain a GitHub repository and want Codex to know how to install dependencies and which checks to run. You'll need Git, Python 3, and a [Codex CLI that supports plugin commands](https://developers.openai.com/codex/cli/reference#codex-plugin). To run a Codex session, you'll also need access to Codex.

## Quickstart

Clone this repository and install the plugin from the checkout:

```bash
git clone https://github.com/jtcchan/codex-cloud-ready.git
cd codex-cloud-ready
codex plugin marketplace add "$PWD"
codex plugin add codex-cloud-ready@codex-cloud-ready
```

Start a new Codex session in the **repository you want to prepare**, not in the plugin checkout. Ask:

```text
Use $setup-codex-cloud to preview the setup for this repository. Flag anything
you couldn't infer. After I approve the plan, apply it, show me the diff, and
run $verify-codex-cloud.
```

Review the results before committing. The setup skill writes `.codex/cloud/setup.sh`, `.codex/cloud/maintenance.sh`, and `.codex/cloud/environment.json`, plus a managed block in `AGENTS.md`. The verifier checks those files without running the installs or your project's tests. See the [setup skill](plugins/codex-cloud-ready/skills/setup-codex-cloud/SKILL.md) for commands you can run without a Codex session.

## Where it fits

- **Good fit:** Projects with recognizable dependency files and checks. The generator looks for common Node, Python, Ruby, Rust, Go, and PHP dependency files. It detects common Node scripts and Go and Rust test commands. Review the plan for commands it missed.
- **Not covered:** Creating a hosted environment, configuring credentials or permissions, enabling GitHub reviews, or proving that a pull request comment triggers a fix or that Codex can push it back.

If you use the GitHub integration, follow OpenAI's [GitHub review guide](https://learn.chatgpt.com/docs/third-party/github) and [legacy environment guide](https://learn.chatgpt.com/docs/environments/cloud-environment). Keep credential values out of Git. Test setup, checks, and any comment-to-fix workflow on a representative hosted pull request before relying on it.

## Test the plugin locally

From this checkout, run the included tests. They don't need a Codex account or cloud environment.

```bash
python3 -m unittest discover -s plugins/codex-cloud-ready/tests -v
```

## License

[MIT](LICENSE)
