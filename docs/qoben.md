# qoben

qoben checks a Go module for test files whose package clause differs from their directory's package.

## Why
An external test package such as `foo_test` is fine, but a mismatched name like `bar` in directory foo makes `go vet` and editors disagree about what the tests can see.

## Install
```sh
pip install ./qoben
```

## Usage
```sh
qoben ./...
qoben --allow-external ./pkg/...
```
```python
from qoben import mismatched_packages
print(mismatched_packages('.'))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
pkg/store/store_test.go  package storage, directory package store
```

## Options
| Flag | Function |
|---|---|
| `--allow-external` | accept the _test suffix form |
| `--json` | machine-readable output |
| `--tags LIST` | build tags to apply |

Build-tagged files are evaluated with the tags given, so platform-specific tests are checked correctly.

## Limits
Generated files marked with a 'Code generated' header are ignored.
