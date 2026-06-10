# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

**alls-green** is a GitHub Composite Action that evaluates whether upstream workflow jobs succeeded. The runtime is a single Python module (`src/normalize_needed_jobs_status.py`) using only the standard library.

There is no web server, database, or package manager lockfile. Development and validation happen by running the Python module locally with mocked GitHub Actions environment files.

## Cursor Cloud specific instructions

### Dependencies

- **Python 3** is the only requirement. No `pip install`, `npm install`, or other dependency step is needed.

### Running the action locally

Set `PYTHONPATH` to `src/` and provide `GITHUB_OUTPUT` and `GITHUB_STEP_SUMMARY` as temp files (the module writes action outputs and step summaries to these paths, same as on a GitHub runner):

```bash
export PYTHONPATH=/workspace/src
export GITHUB_OUTPUT=$(mktemp)
export GITHUB_STEP_SUMMARY=$(mktemp)

python3 -m normalize_needed_jobs_status \
  '<allowed-failures>' \
  '<allowed-skips>' \
  '<jobs-json>'
```

Example (all required jobs succeed):

```bash
python3 -m normalize_needed_jobs_status '[]' '[]' \
  '{"build":{"result":"success"},"tests":{"result":"success"}}'
```

Inspect results with `cat "$GITHUB_OUTPUT"` and `cat "$GITHUB_STEP_SUMMARY"`. Exit code `0` means the matrix passed; `1` means it failed.

### Testing

- **Local smoke tests:** Mirror scenarios in `.github/workflows/self-smoke-test-action.yml` by passing the same `allowed-failures`, `allowed-skips`, and `jobs` JSON the workflow uses.
- **CI E2E:** Push or open a PR to trigger the `Action self-check / smoke-test` workflow on GitHub Actions. That workflow is the authoritative end-to-end test; it cannot be fully reproduced outside GitHub without `act` or similar tooling.

### Lint / build

There is no configured linter or build step in this repository. Validation is the local Python smoke tests and/or the GitHub Actions self-smoke workflow.
