# matav

matav detects broken relative links between Markdown files in a repository.

## Why
Moving or renaming a doc breaks every link to it. GitHub renders the link but the target is a 404. The check resolves each relative link against the files on disk.

## Install
```sh
go install github.com/matav-dev/matav/cmd/matav@latest
```

## Usage
```sh
matav docs/
matav --root . README.md
```
```go
findings, err := matav.BrokenLinks("docs")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
matav exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `matav docs/` on a project that has the mistake:
```
docs/guide/deploy.md:14  link ../setup/install.md does not exist (moved to ../install.md?)
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | root for absolute paths |
| `--json` | output findings as JSON |
| `--case` | flag links whose case differs from the file name |

## In CI
Because it only parses the files, matav gives the same answer on a laptop and on a build server. Point matav at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: matav
  run: matav docs/
```

## Configuration
Defaults can live in a `.matav.toml` file at the repository root, which matav reads before parsing flags.
```toml
root = "."
json = true
case = true
```

## Limits
External URLs are out of scope for this tool.
