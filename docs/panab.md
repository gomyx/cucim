# panab

panab is a linter that detects Prometheus alerting rules with expressions that reference metrics no target exports.

## Why
A renamed metric makes its alert silently never fire. Everything looks green while the problem goes unwatched. The check compares rule expressions with metric names from a scrape.

## Install
```sh
go install codeberg.org/panab/panab@latest
```

## Usage
```sh
panab rules/*.yml --metrics metrics.txt
panab --prometheus http://localhost:9090 rules/
```
```go
findings, err := panab.DeadAlerts("rules")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
panab returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `panab rules/*.yml --metrics metrics.txt` that catches the mistake shows:
```
rules/api.yml:22  alert HighErrorRate uses http_requests_errors_total, which no target exports
```

## Options
| Flag | What it does |
|---|---|
| `--metrics FILE` | scraped metric names |
| `--prometheus URL` | read names from a running server |
| `--json` | output findings as JSON |

## In CI
Most teams run panab as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Point panab at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: panab
      name: panab
      entry: panab rules/*.yml --metrics metrics.txt
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.panab.toml` file at the repository root, which panab reads before parsing flags.
```toml
metrics = "metrics.txt"
prometheus = "http://localhost:9090"
json = true
```

## Limits
Metrics that appear only during incidents look missing. Use an allow list for those.
