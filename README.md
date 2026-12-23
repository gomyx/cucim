# cucim

Small TypeScript command for changelog score across version strings, written so the output can be committed and diffed.

cucim - changelog score for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about changelog score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/cucim/releases) and [wiki](https://github.com/gomyx/cucim/wiki)

## Getting it

```sh
npm install github:gomyx/cucim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cucim sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
cucim [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
cucim [note] version #2: a leading v is common in tags but not part of the semver gra
cucim [repair] version #3: build metadata after + is ignored for precedence
cucim [repair] version #4: pre-release versions sort before the release with the same c
cucim [repair] version #5: numeric pre-release identifiers compare numerically, others 
cucim [pass] version #6: leading zeros in numeric fields are invalid
cucim [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
cucim [repair] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Docs files

- https://raw.githubusercontent.com/gomyx/cucim/main/docs/labov.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/sebis.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/rafiz.md
- https://raw.githubusercontent.com/fehoz/cojoz/main/docs/nugut.md
- https://raw.githubusercontent.com/fehoz/vajaw/main/docs/tebev.md
