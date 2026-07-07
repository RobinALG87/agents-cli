# Local-First Workflows

This guide helps you build and test agents safely on a local machine before touching deployment resources.

## Why local-first

Use a local-first workflow when you want to:

- Validate behavior quickly in a disposable workspace.
- Iterate on prompts and tools without spending cloud budget.
- Keep production changes predictable by separating local experimentation from deployment.

The default pattern is:

1. Create a minimal project with `--prototype`.
2. Install local dependencies.
3. Start a local test surface (`playground` or `run`).
4. Add/adjust evals and keep iterating locally.
5. Only then add deployment infrastructure.

## Workspace preparation

A clean workspace lowers risk and makes cleanup easier.

1. Create the project outside existing source folders.
2. Pick a short project name (no spaces or underscore).
3. Add `.gitignore` entries for generated artifacts before first run:

   ```gitignore
   .google-agents-cli/
   .venv/
   __pycache__/
   .pytest_cache/
   .ruff_cache/
   dist/
   build/
   ```

4. Keep one version of credentials or API keys per workspace file.
5. Verify the project root has `agents-cli-manifest.yaml` before local commands.

```bash
agents-cli info
```

If `info` cannot read the manifest, you are likely outside the project directory.

## Safe local execution patterns

### Start with prototype mode

```bash
agents-cli create my-agent --prototype --yes
cd my-agent
agents-cli install
```

`--prototype` keeps project files small by skipping Terraform and CI/CD while preserving the full local workflow.

### Local web testing

```bash
agents-cli playground
```

Use this for manual flow checks. It starts on `http://localhost:8080` and reloads when `app/agent.py` changes.

### Quick non-interactive checks

```bash
agents-cli run "Summarize the following:"
```

To avoid repeated startup overhead in short loops:

```bash
agents-cli run --start-server "What can you do?"
agents-cli run --start-server "Tell me one fact"
agents-cli run --stop-server
```

### Remote mode checks without local process changes

Use `--url` when you already have a deployed endpoint:

```bash
agents-cli run --url https://example-agent.example.com --mode adk "Ping"
```

This avoids starting local background processes and keeps local resources untouched.

## Low-resource mode

Use these settings to reduce local resource use during experimentation:

- Prefer `--prototype` over full deployment flags.
- Keep local loops to short prompts (`--session-id` only when needed).
- Start with `--reload_agents` enabled only while actively editing code.

```bash
# Minimal local footprint
agents-cli playground --reload_agents
```

When you are actively testing repeated prompts, disable reload to reduce CPU churn.

```bash
# Lower overhead for repeat runs
agents-cli playground --no-reload_agents --port 8080
```

For deployed targets, preview resource choices first with dry-run.

```bash
agents-cli deploy --dry-run
```

Then apply smaller values in a separate deploy command only after the preview looks right.

```bash
agents-cli deploy --memory 512Mi --concurrency 4
```

## Deployment transition checklist

Only move past local-first mode when your local eval loop is stable:

- Basic tool-call flow works in `agents-cli run` and `playground`.
- Default eval dataset runs and grades successfully.
- You understand where local logs and artifacts are written.

Then add production shape:

```bash
agents-cli scaffold enhance --deployment-target cloud_run
agents-cli deploy
```

## Keep it reversible

Keep these actions in your local-only phase:

- Use `--dry-run` before `deploy` or `infra` operations.
- Add one infrastructure step at a time.
- Avoid sharing credentials across experiments.

This keeps the workspace easy to reset if a run changes behavior unexpectedly.
