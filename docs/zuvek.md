# zuvek

zuvek finds SQL migration files whose numeric prefixes collide or skip.

## Why
Two branches that each add migration 0042 merge cleanly as files but break the migration runner, which applies one and refuses the other.

## Install
```sh
pip install ./zuvek
```

## Usage
```sh
zuvek migrations/
zuvek --pattern '^V(\d+)__' db/
```
```python
from zuvek import check_sequence
print(check_sequence('migrations/').collisions)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
0042_add_index.sql and 0042_rename_column.sql share number 42
```

## Options
| Flag | Function |
|---|---|
| `--pattern REGEX` | how to extract the number from a file name |
| `--allow-gaps` | only report collisions |
| `--base REF` | compare against files on a git ref |

With `--base main` it reports only collisions introduced by the current branch.

## Limits
Repeatable migrations without a number, such as R__views.sql, are not part of the sequence check.
