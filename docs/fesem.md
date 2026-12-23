# fesem

fesem checks Nomad job files for task groups without `restart` or `reschedule` policies set.

## Why
Defaults retry a failing task a few times and then give up for the interval. For batch jobs that means silent failures. Explicit policies show the intent.

## Install
```sh
go install github.com/fesem-dev/fesem/cmd/fesem@latest
```

## Usage
```sh
fesem jobs/
fesem api.nomad.hcl
```
```go
findings, err := fesem.MissingPolicies("jobs")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When fesem detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `fesem jobs/` meets this mistake, the report reads:
```
jobs/api.nomad.hcl:14  group "api" has no restart block; defaults allow 2 attempts per 30m
```

## Options
| Flag | What it does |
|---|---|
| `--type TYPE` | only check service, batch or system jobs |
| `--json` | output findings as JSON |
| `--strict` | also require update stanzas on services |

## In CI
fesem works well as one step among other linters, because it checks a single thing and says exactly where. fesem needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- repo: local
  hooks:
    - id: fesem
      name: fesem
      entry: fesem jobs/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.fesem.toml` file at the repository root, which fesem reads before parsing flags.
```toml
json = true
strict = true
```

## Limits
HCL variables are evaluated with defaults only. Nomad packs are not rendered.
