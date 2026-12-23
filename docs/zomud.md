# zomud

zomud checks servers for TLS 1.0, TLS 1.1 and weak cipher suites still enabled.

## Why
Old protocol versions and ciphers fail compliance checks and enable downgrade attacks. They often stay on after a migration because nobody tested. The check tries each version and lists what succeeds.

## Install
```sh
python -m pip install --user zomud
```

## Usage
```sh
zomud example.com:443
zomud --hosts hosts.txt
```
```python
from zomud import weak_tls

for f in weak_tls("example.com:443"):
    print(f"{f.path}:{f.line} {f.message}")
```
zomud exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `zomud example.com:443` reports:
```
mail.example.com:443  accepts TLS 1.0 with TLS_RSA_WITH_3DES_EDE_CBC_SHA
```

## Options
| Flag | What it does |
|---|---|
| `--hosts FILE` | host list |
| `--json` | output findings as JSON |
| `--starttls PROTO` | smtp, imap or postgres |

## In CI
zomud is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, zomud gives the same answer on a laptop and on a build server.
```yaml
zomud:
  stage: test
  script:
    - zomud example.com:443
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zomud]`, so local runs and CI use the same settings.
```toml
[tool.zomud]
hosts = "hosts.txt"
json = true
```

## Limits
It depends on the local TLS library supporting old versions for testing.
