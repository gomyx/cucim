# cuwop

cuwop checks HTML pages for forms that submit passwords over plain http.

## Why
Mixed setups, such as an https page posting to an http action, still send the password in clear text, and some browsers only warn faintly.

## Install
```sh
pip install ./cuwop
```

## Usage
```sh
cuwop site/
cuwop --url https://example.test/login
```
```python
from cuwop import insecure_forms
for f in insecure_forms('site/'):
    print(f.page, f.action)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
login.html  form action http://auth.example.test/session posts a password field
```

## Options
| Flag | Function |
|---|---|
| `--url URL` | fetch and check a live page |
| `--base URL` | resolve relative actions against this base |
| `--json` | report as JSON |

Relative actions are resolved against the page's own address or the `<base>` element when present.

## Limits
Forms built by JavaScript after page load are not seen, because only the served HTML is parsed.
