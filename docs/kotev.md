# kotev

kotev is a linter that detects tab characters used for indentation in YAML files.

## Why
The YAML spec forbids tabs for indentation, yet many editors insert them silently. Some parsers reject the file with a vague syntax error, while lenient ones accept it and shift a key into the wrong block. A clear line and column saves a lot of guessing.

## Install
```sh
npm install -g kotev
```

## Usage
```sh
kotev "**/*.yml"
kotev --fix .github/
```
```javascript
import { findTabs } from "kotev";

const report = await findTabs(".github");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps kotev easy to wire into scripts. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `kotev "**/*.yml"` on a project that has the mistake:
```
.github/dependabot.yml:7:1  tab used for indentation; YAML allows spaces only
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | replace leading tabs with spaces |
| `--width N` | spaces per tab when fixing (default 2) |
| `--include-comments` | also flag tabs inside comment lines |

## In CI
kotev works well as one step among other linters, because it checks a single thing and says exactly where. Point kotev at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
kotev:
  stage: test
  script:
    - kotev "**/*.yml"
```

## Configuration
Defaults can live in a `.kotevrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "fix": true,
  "include_comments": true
}
```

## Limits
Tabs inside quoted strings are left alone because they are valid there. It does not reformat any other whitespace.
