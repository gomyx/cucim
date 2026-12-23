# lazut

lazut audits Avro and JSON schemas for changes that break backward compatibility.

## Why
Removing a field or changing its type breaks consumers reading old data. Schema registries reject some changes but only at publish time. The audit compares two versions and lists each breaking change.

## Install
```sh
python -m pip install --user lazut
```

## Usage
```sh
lazut schemas/order.avsc --against v1/order.avsc
lazut --git-base origin/main schemas/
```
```python
import lazut

report = lazut.breaking_changes("schemas/order.avsc")
if report.findings:
    raise SystemExit(report.summary())
```
When lazut detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `lazut schemas/order.avsc --against v1/order.avsc` meets this mistake, the report reads:
```
order.avsc: field "discount" removed without default; old records cannot be read by the new schema
```

## Options
| Flag | What it does |
|---|---|
| `--against FILE` | previous schema |
| `--git-base REF` | compare with files at this ref |
| `--mode NAME` | backward, forward or full |

## In CI
Most teams run lazut as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Point lazut at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: lazut
      name: lazut
      entry: lazut schemas/order.avsc --against v1/order.avsc
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.lazut]`, so local runs and CI use the same settings.
```toml
[tool.lazut]
against = "v1/order.avsc"
git_base = "origin/main"
```

## Limits
It follows Avro resolution rules. JSON Schema support covers common keywords.
