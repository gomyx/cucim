# puvuk

puvuk is a linter that checks GitHub Actions workflows for `${{ }}` expressions interpolated straight into `run:` scripts.

## Why
Values like `github.event.issue.title` are controlled by whoever opens the issue. Pasting them into a shell script lets that person inject commands into your runner. Passing them through `env:` instead fixes the problem.

## Install
```sh
go install codeberg.org/puvuk/puvuk@latest
```

## Usage
```sh
puvuk .github/workflows/
puvuk --contexts github.event,github.head_ref .github/workflows/triage.yml
```
```go
findings, err := puvuk.ScriptInjection(".github/workflows")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
puvuk exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `puvuk .github/workflows/` that catches the mistake shows:
```
triage.yml:31:14  ${{ github.event.issue.title }} is expanded inside run:; pass it via env instead
```

## Options
| Flag | What it does |
|---|---|
| `--contexts LIST` | contexts treated as untrusted input |
| `--all-contexts` | flag every expression inside run blocks |
| `--format sarif` | write a SARIF report |

## In CI
Most teams run puvuk as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. A first run of puvuk on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: puvuk
  run: puvuk .github/workflows/
```

## Configuration
Defaults can live in a `.puvuk.toml` file at the repository root, which puvuk reads before parsing flags.
```toml
contexts = "github.event,github.head_ref"
all_contexts = true
```

## Limits
Composite actions in other repositories are not fetched. Expressions inside `with:` inputs are only reported when the action is local.
