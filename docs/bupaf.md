# bupaf

bupaf is a linter that checks i18n message files for placeholders that differ between the source and a translation.

## Why
A translation missing `{count}` shows the raw text or crashes the formatter. Translators sometimes translate the placeholder name too. The check compares placeholder sets per key.

## Install
```sh
npm install -g bupaf
```

## Usage
```sh
bupaf locales/
bupaf --source en locales/
```
```javascript
const { placeholderMismatch } = require("bupaf");

const findings = await placeholderMismatch("locales");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
bupaf returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `bupaf locales/` meets this mistake, the report reads:
```
locales/de.json "cart.items": missing {count}; has {anzahl}
```

## Options
| Flag | What it does |
|---|---|
| `--source LANG` | reference locale |
| `--json` | output findings as JSON |
| `--format NAME` | icu, i18next or gettext syntax |

## In CI
Point bupaf at a single file while editing, or at the repository root in CI to audit everything at once. bupaf needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
bupaf:
  stage: test
  script:
    - bupaf locales/
```

## Configuration
Defaults can live in a `.bupafrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "source": "en",
  "json": true
}
```

## Limits
Plural and select branches are compared one by one.
