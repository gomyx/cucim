# gekob

gekob audits Ansible files for secrets in plain text that should be in Vault.

## Why
Passwords in `group_vars` live forever in git history. Ansible Vault or an external lookup keeps them out of the repository. The audit flags variables with secret-looking names and unencrypted values.

## Install
```sh
pipx install gekob
```

## Usage
```sh
gekob group_vars/
gekob --names "*pass*,*token*" inventory/
```
```python
from pathlib import Path
from gekob import plain_secrets

problems = list(plain_secrets(Path("group_vars")))
print(len(problems), "problems")
```
gekob exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `gekob group_vars/` that catches the mistake shows:
```
group_vars/db.yml:4  db_password is a plain string; encrypt it with ansible-vault
```

## Options
| Flag | What it does |
|---|---|
| `--names GLOBS` | variable names treated as secrets |
| `--json` | output findings as JSON |
| `--allow-lookups` | accept values that call lookup plugins |

## In CI
Point gekob at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run gekob as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: gekob
  run: gekob group_vars/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.gekob]`, so local runs and CI use the same settings.
```toml
[tool.gekob]
names = "*pass*,*token*"
json = true
allow_lookups = true
```

## Limits
Vault-encrypted strings are recognised by their header. It never decrypts anything.
