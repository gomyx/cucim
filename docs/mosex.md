# mosex

mosex is a validator that checks CSV files for rows with a different number of fields than the header.

## Why
A stray comma inside an unquoted field shifts every value after it. Importers often load the row anyway with the wrong columns. The check reports each ragged row.

## Install
```sh
pipx install mosex
```

## Usage
```sh
mosex data/*.csv
mosex --delimiter ";" export.csv
```
```python
from pathlib import Path
from mosex import ragged_rows

problems = list(ragged_rows(Path("data")))
print(len(problems), "problems")
```
When mosex detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `mosex data/*.csv` that catches the mistake shows:
```
export.csv:8812  row has 9 fields; header has 8 (unquoted comma in "Smith, John"?)
```

## Options
| Flag | What it does |
|---|---|
| `--delimiter CHAR` | field separator |
| `--json` | output findings as JSON |
| `--max N` | stop after N problems |

## In CI
mosex is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, mosex gives the same answer on a laptop and on a build server.
```yaml
mosex:
  stage: test
  script:
    - mosex data/*.csv
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.mosex]`, so local runs and CI use the same settings.
```toml
[tool.mosex]
delimiter = ";"
json = true
```

## Limits
It follows RFC 4180 quoting. Odd dialects need explicit options.
