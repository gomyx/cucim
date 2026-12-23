# mamas

mamas audits websites for missing security headers like Content-Security-Policy and Strict-Transport-Security.

## Why
Missing headers leave clickjacking and downgrade attacks open. Headers set on one route are often missing on others served by a different handler. The audit fetches a list of pages and checks each response.

## Install
```sh
python -m pip install --user mamas
```

## Usage
```sh
mamas https://staging.example.test/
mamas --urls urls.txt --require csp,hsts
```
```python
from pathlib import Path
from mamas import missing_headers

problems = list(missing_headers(Path("https://staging.example.test/")))
print(len(problems), "problems")
```
When mamas detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `mamas https://staging.example.test/` that catches the mistake shows:
```
https://staging.example.test/admin  no Strict-Transport-Security; no Content-Security-Policy
```

## Options
| Flag | What it does |
|---|---|
| `--urls FILE` | list of URLs to check |
| `--require LIST` | headers that must be present |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, mamas gives the same answer on a laptop and on a build server. Running mamas in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: mamas
      name: mamas
      entry: mamas https://staging.example.test/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.mamas]`, so local runs and CI use the same settings.
```toml
[tool.mamas]
urls = "urls.txt"
require = "csp,hsts"
json = true
```

## Limits
It reads headers only and does not judge how strict a CSP is.
