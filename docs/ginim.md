# ginim

ginim checks Apache `.htaccess` files for rewrite rules that loop or never match.

## Why
A rule that rewrites to a path the same rule matches again ends in a 500 error after ten rounds. These loops show up only for certain URLs. The check tests rules against sample paths.

## Install
```sh
go install codeberg.org/ginim/ginim@latest
```

## Usage
```sh
ginim public/.htaccess
ginim --paths paths.txt .htaccess
```
```go
findings, err := ginim.RewriteLoops("public/.htaccess")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When ginim detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `ginim public/.htaccess` on a tree with this mistake prints a line like:
```
.htaccess:12  RewriteRule ^(.*)$ /index.php/$1 matches its own output; add a RewriteCond
```

## Options
| Flag | What it does |
|---|---|
| `--paths FILE` | sample request paths |
| `--json` | output findings as JSON |
| `--flags` | flag rules missing [L] |

## In CI
Running ginim in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of ginim on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: ginim
      name: ginim
      entry: ginim public/.htaccess
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.ginim.toml` file at the repository root, which ginim reads before parsing flags.
```toml
paths = "paths.txt"
json = true
flags = true
```

## Limits
Server-level config and module order are not modelled.
