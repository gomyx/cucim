# semup

semup checks Terraform backends for state stored without encryption or locking.

## Why
An S3 backend without `dynamodb_table` or `use_lockfile` lets two applies run at once and corrupt state. Missing `encrypt = true` stores secrets in plain text. Both are one-line fixes once noticed.

## Install
```sh
pipx install semup
```

## Usage
```sh
semup .
semup environments/*/
```
```python
import semup

report = semup.backend_safety(".")
if report.findings:
    raise SystemExit(report.summary())
```
Problems make semup exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `semup .` that catches the mistake shows:
```
backend.tf:2  s3 backend has no locking (dynamodb_table or use_lockfile) and encrypt is not true
```

## Options
| Flag | What it does |
|---|---|
| `--kinds LIST` | backend types to check |
| `--json` | output findings as JSON |
| `--partial` | also check backend config files passed with -backend-config |

## In CI
A first run of semup on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Running semup in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: semup
      name: semup
      entry: semup .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.semup]`, so local runs and CI use the same settings.
```toml
[tool.semup]
json = true
partial = true
```

## Limits
Settings passed on the command line are not visible. Remote backends like Terraform Cloud are skipped.
