# lefib

lefib is a linter that checks HTML pages for duplicate `id` attributes.

## Why
Duplicate ids break label links, anchors and `getElementById`, which returns only the first match. Screen readers may announce the wrong label for a field. Templates that repeat a component are the usual cause.

## Install
```sh
npm install --save-dev lefib
```

## Usage
```sh
lefib dist/**/*.html
lefib --url http://localhost:3000/
```
```javascript
import { duplicateIds } from "lefib";

const report = await duplicateIds("dist");
process.exitCode = report.findings.length ? 1 : 0;
```
lefib returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `lefib dist/**/*.html` meets this mistake, the report reads:
```
dist/checkout.html:212  id "email" also used at line 88
```

## Options
| Flag | What it does |
|---|---|
| `--url URL` | check a rendered page from a dev server |
| `--json` | output findings as JSON |
| `--ignore ID` | skip an id you cannot change |

## In CI
Most teams run lefib as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Point lefib at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
lefib:
  stage: test
  script:
    - lefib dist/**/*.html
```

## Configuration
Defaults can live in a `.lefibrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "url": "http://localhost:3000/",
  "json": true
}
```

## Limits
It checks static HTML. Ids added later by scripts are only seen with --url.
