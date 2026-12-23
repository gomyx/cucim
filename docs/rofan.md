# rofan

rofan audits OpenAPI changes between two versions for breaking changes to clients.

## Why
Removing a response field, adding a required parameter or narrowing an enum breaks existing clients. These changes slip into minor releases. The audit compares two specs and lists each breaking change.

## Install
```sh
go install github.com/rofan-dev/rofan/cmd/rofan@latest
```

## Usage
```sh
rofan --base v1.yaml --head v2.yaml
rofan --git-base origin/main openapi.yaml
```
```go
findings, err := rofan.BreakingChanges("openapi.yaml")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When rofan detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `rofan --base v1.yaml --head v2.yaml` that catches the mistake shows:
```
GET /orders: query parameter "status" became required
```

## Options
| Flag | What it does |
|---|---|
| `--base FILE` | old spec |
| `--head FILE` | new spec |
| `--json` | output findings as JSON |

## In CI
rofan works well as one step among other linters, because it checks a single thing and says exactly where. Running rofan in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
rofan:
  stage: test
  script:
    - rofan --base v1.yaml --head v2.yaml
```

## Configuration
Defaults can live in a `.rofan.toml` file at the repository root, which rofan reads before parsing flags.
```toml
base = "v1.yaml"
head = "v2.yaml"
json = true
```

## Limits
It does not know which endpoints clients actually call.
