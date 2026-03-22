# E2E Affected Tests POC (Phase 0)

AI-driven selection of which E2E (Playwright) tests to run from a **git diff**. The script prints **changed files**, the **model response**, **selected test paths**, and a suggested `npx playwright test ...` command. It does **not** run Playwright itself.

This POC currently uses a **fixed list** of Playwright specs (see `scripts/select_tests.py`). The list can be extended toward a larger suite (e.g. ~80 tests) with matching entries in `test_summaries.json`.

## Requirements

- **Python 3** + `pip`
- **Git** (for `git diff` when using `--base` / `--head`)
- **OmegaAI-Mono** (or equivalent) cloned locally — contains `Worklist-2/playwright/` and the app code you diff against
- **Azure OpenAI** deployment (chat completions), credentials in `scripts/.env` (see `.env.example`)

## Quick start

```bash
cd E2E-Affected-Tests-POC/scripts
pip install -r requirements.txt
cp .env.example .env   # then edit .env with your Azure values
python generate_summaries.py --repo /path/to/OmegaAI-Mono
python select_tests.py --repo /path/to/OmegaAI-Mono --base master --head HEAD
```

If this folder lives **inside** OmegaAI-Mono at `OmegaAI-Mono/E2E-Affected-Tests-POC/scripts/`:

```bash
python generate_summaries.py --repo ..\..
python select_tests.py --repo ..\.. --base master --head HEAD
```

## Configuration

Copy `scripts/.env.example` → `scripts/.env` and set:

| Variable | Description |
|----------|-------------|
| `AZURE_OPENAI_API_KEY` | API key |
| `AZURE_OPENAI_ENDPOINT` | Resource URL (no path suffix) |
| `AZURE_OPENAI_DEPLOYMENT` | Deployment name |
| `AZURE_OPENAI_API_VERSION` | e.g. `2025-01-01-preview` (match your resource) |

For **gpt-5-mini** and similar models, use `max_completion_tokens` (already used in scripts); increase if replies are empty.

## Scripts

| Script | Purpose |
|--------|---------|
| `generate_summaries.py` | Calls Azure OpenAI to build `test_summaries.json` (one-line description per test). Run when tests change. |
| `select_tests.py` | Builds prompt from diff + summaries, calls Azure OpenAI, outputs selected paths and suggested Playwright command. |

### `select_tests.py` options

- `--repo` – Root of the app repo (default `../OmegaAI-Mono` if run from elsewhere).
- `--base`, `--head` – Git refs for `git diff` (defaults: `master`, `HEAD`).
- `--diff-file` – Use a saved unified diff instead of `git diff`.
- `--approach` – `summaries` (default) or `full` (send full spec content; needs more tokens).
- `--dry-run` – Build prompt only; no API call.

### Selection behavior

- **Successful API** + empty or unparseable model text → **no tests** selected (no `npx` line).
- **API / transport failure** → **fallback: all configured tests** (safe default); warning on stderr.

Raw assistant text is written to `scripts/last_model_response.txt` (gitignored).

## Patch-based workflow (local only)

To simulate a change without pushing:

```bash
cd /path/to/OmegaAI-Mono
git checkout -b poc-diff-test master
git apply /path/to/patches/affects-login.patch
git add -A && git commit -m "POC: local patch"
cd E2E-Affected-Tests-POC/scripts
python select_tests.py --repo ..\.. --base master --head HEAD
```

Patch files may live in this POC repo under `example-diffs/` or in a separate folder; use the path that matches your machine.

**Do not push** `poc-diff-test` to company remotes if policy requires local-only POC work.

## Optional: run selected Playwright tests

From `OmegaAI-Mono/Worklist-2`:

```bash
npx playwright test playwright/<path-from-output> ...
```

## Standalone GitHub repo (`e2e-affected-tests-poc`)

You can copy **only this folder** to its own repository for demos. Teammates still need a local **OmegaAI-Mono** clone and must pass `--repo` to that path. Do **not** commit `scripts/.env`; use `.env.example` only.

## Folder layout

```
E2E-Affected-Tests-POC/
  .gitignore
  README.md
  example-diffs/          # optional: .patch files for experiments
  scripts/
    .env.example
    requirements.txt
    select_tests.py
    generate_summaries.py
    test_summaries.json   # generated; may be committed for demos
```

## Ground truth (optional)

If you add **MAPPING.md**, map each patch to expected tests to score accuracy against **Selected tests** output.
