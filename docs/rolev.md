# rolev

rolev checks Ansible playbooks for tasks that use `shell` or `command` where a module exists.

## Why
`shell: apt-get install nginx` always reports changed and cannot run in check mode. The `apt` module handles idempotency and dry runs for you. The check suggests the module for common commands.

## Install
```sh
pip install rolev
```

## Usage
```sh
rolev site.yml
rolev roles/
```
```python
from rolev import shell_instead_of_module

for f in shell_instead_of_module("site.yml"):
    print(f"{f.path}:{f.line} {f.message}")
```
When rolev detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `rolev site.yml` reports:
```
roles/web/tasks/main.yml:14  shell: "systemctl restart nginx"; use ansible.builtin.systemd
```

## Options
| Flag | What it does |
|---|---|
| `--allow CMD` | accept a command you must run by hand |
| `--json` | output findings as JSON |
| `--changed-when` | also flag shell tasks without changed_when |

## In CI
Point rolev at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, rolev gives the same answer on a laptop and on a build server.
```yaml
rolev:
  stage: test
  script:
    - rolev site.yml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.rolev]`, so local runs and CI use the same settings.
```toml
[tool.rolev]
json = true
changed_when = true
```

## Limits
It knows a fixed list of command-to-module mappings. Custom collections are not searched.
