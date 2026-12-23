# tovor

tovor is a validator that detects Ansible variables used in templates or tasks that no inventory, role default or vars file defines.

## Why
An undefined variable fails the play at the exact task, often after many hosts were already changed. Typos in variable names are the usual cause. Finding them before a run avoids half-applied changes.

## Install
```sh
pip install tovor
```

## Usage
```sh
tovor site.yml -i inventory/prod
tovor roles/web
```
```python
from pathlib import Path
from tovor import undefined_vars

problems = list(undefined_vars(Path("site.yml")))
print(len(problems), "problems")
```
A non-zero exit from tovor means it detected at least one problem, so a CI step fails without extra glue. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `tovor site.yml -i inventory/prod` on a project that has the mistake:
```
roles/web/templates/nginx.conf.j2:12  "server_nmae" is not defined anywhere (did you mean server_name?)
```

## Options
| Flag | What it does |
|---|---|
| `-i PATH` | inventory to read variables from |
| `--extra NAMES` | variables provided with -e at run time |
| `--json` | output findings as JSON |

## In CI
tovor needs no network access and no running services, which makes it safe for locked-down build agents. Running tovor in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
tovor:
  stage: test
  script:
    - tovor site.yml -i inventory/prod
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tovor]`, so local runs and CI use the same settings.
```toml
[tool.tovor]
i = "inventory/prod"
json = true
```

## Limits
Facts gathered at run time are known only from a built-in list. Variables registered by tasks are tracked.
