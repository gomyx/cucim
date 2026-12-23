# bexor

bexor finds TLS private key files in a directory tree that are readable by group or others.

## Why
Deploy scripts that copy keys with default permissions leave them world-readable. The server still works, so the problem stays invisible until an audit.

## Install
```sh
pip install ./bexor
```

## Usage
```sh
bexor /etc/ssl
bexor --fix /srv/certs
```
```python
from bexor import loose_keys
for p in loose_keys('/etc/ssl'):
    print(p.path, oct(p.mode))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
/srv/certs/api.key  mode 0644 (readable by group and others)
```

## Options
| Flag | Function |
|---|---|
| `--fix` | chmod findings to 0600 |
| `--owner USER` | also require this owner |
| `--follow` | follow symlinks |

Key detection reads the PEM header, so renamed files such as `site.crt` that actually hold a key are found too.

## Limits
Keys inside PKCS#12 bundles are not opened; use --names to list them separately.
