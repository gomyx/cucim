# nizub

nizub checks Terraform providers for missing version constraints in `required_providers`.

## Why
Without a constraint, `terraform init` picks the newest provider. A major provider release can change defaults and plan to destroy resources. A version range in every module prevents that surprise.

## Install
```sh
pipx install nizub
```

## Usage
```sh
nizub .
nizub --recursive modules/
```
```python
from nizub import unpinned_providers

for f in unpinned_providers("."):
    print(f"{f.path}:{f.line} {f.message}")
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps nizub easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `nizub .` on a project that has the mistake:
```
versions.tf:4  provider "aws" has no version constraint
```

## Options
| Flag | What it does |
|---|---|
| `--recursive` | check every module directory |
| `--lock` | compare with .terraform.lock.hcl |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, nizub gives the same answer on a laptop and on a build server. Most teams run nizub as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: nizub
      name: nizub
      entry: nizub .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nizub]`, so local runs and CI use the same settings.
```toml
[tool.nizub]
recursive = true
lock = true
json = true
```

## Limits
It does not choose versions for you. Providers configured only through implicit use are still reported.
