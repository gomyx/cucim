# sebis

sebis is a validator that detects Maven POMs where the same dependency appears with different versions in several modules.

## Why
Each module resolves its own version, so the application can bundle two versions of a library. Errors like NoSuchMethodError then appear only at run time. Managing versions in a parent fixes it.

## Install
```sh
curl -fsSLo sebis.jar https://repo1.maven.org/maven2/dev/sebis/sebis-cli/1.4.0/sebis-cli-1.4.0.jar
```

## Usage
```sh
sebis pom.xml
sebis --modules services/
```
```java
var report = Sebis.versionSplits(Path.of("pom.xml"));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
A non-zero exit from sebis means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `sebis pom.xml` that catches the mistake shows:
```
jackson-databind: 2.15.2 in services/api, 2.17.1 in services/worker
```

## Options
| Flag | What it does |
|---|---|
| `--modules DIR` | modules to scan |
| `--json` | output findings as JSON |
| `--managed-ok` | accept versions overridden through dependencyManagement |

## In CI
Running sebis in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Point sebis at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: sebis
      name: sebis
      entry: sebis pom.xml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.sebis.toml` file at the repository root, which sebis reads before parsing flags.
```toml
modules = "services/"
json = true
managed_ok = true
```

## Limits
Transitive versions are not resolved; it reads declared versions only.
