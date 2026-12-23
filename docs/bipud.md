# bipud

bipud checks conda `environment.yml` files for pip packages that are also listed as conda packages.

## Why
Installing the same package from conda and pip leaves two copies, and imports pick whichever comes first. Errors then look random. The check lists each overlap.

## Install
```sh
pip install bipud
```

## Usage
```sh
bipud environment.yml
bipud envs/*.yml
```
```python
from bipud import mixed_sources

for f in mixed_sources("environment.yml"):
    print(f"{f.path}:{f.line} {f.message}")
```
When bipud detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `bipud environment.yml` reports:
```
environment.yml:18  numpy installed by both conda (1.26) and pip (2.0.1)
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--names FILE` | extra conda-to-pip name mappings |
| `--channels` | also flag packages from more than one channel |

## In CI
Most teams run bipud as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Running bipud in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: bipud
      name: bipud
      entry: bipud environment.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.bipud]`, so local runs and CI use the same settings.
```toml
[tool.bipud]
json = true
channels = true
```

## Limits
Package name differences between conda and PyPI are handled through a built-in map.
