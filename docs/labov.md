# labov

labov is a linter that detects HCL and TOML-style config files where the same key is set in two includes that are loaded together.

## Why
Many services load a base file and then an override directory in name order. When two overrides set the same key, the winner depends on file names like `10-` and `20-`. The check lists every key set more than once and who wins.

## Install
```sh
go install github.com/labov-dev/labov/cmd/labov@latest
```

## Usage
```sh
labov /etc/myapp/conf.d
labov --order lexical --base base.toml conf.d/
```
```go
findings, err := labov.OverlappingKeys("conf.d")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
labov returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `labov /etc/myapp/conf.d` meets this mistake, the report reads:
```
conf.d/20-tuning.toml:4  "workers" also set in conf.d/15-local.toml:2; 20-tuning wins by load order
```

## Options
| Flag | What it does |
|---|---|
| `--order MODE` | lexical or natural sort of file names |
| `--base FILE` | include a base file loaded before the directory |
| `--only-conflicts` | ignore keys set twice to the same value |

## In CI
Running labov in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. labov is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: labov
  run: labov /etc/myapp/conf.d
```

## Configuration
Defaults can live in a `.labov.toml` file at the repository root, which labov reads before parsing flags.
```toml
order = "lexical"
base = "base.toml"
only_conflicts = true
```

## Limits
It assumes the loader reads files in sorted order. Programs that merge lists rather than replace them are not modelled.
