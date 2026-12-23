# fizeb

fizeb detects JavaScript `setInterval` and event listeners added in components without being removed.

## Why
Listeners added on mount and never removed pile up on every navigation. Memory grows and handlers run many times. The check matches each add with a cleanup.

## Install
```sh
npm install -g fizeb
```

## Usage
```sh
fizeb src/
fizeb --framework vue src/
```
```typescript
import { leakedListeners } from "fizeb";

for (const f of await leakedListeners("src")) {
  console.warn(f.rule, f.location, f.message);
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps fizeb easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `fizeb src/` on a tree with this mistake prints a line like:
```
src/widgets/Clock.jsx:12  setInterval in useEffect has no clearInterval in the cleanup function
```

## Options
| Flag | What it does |
|---|---|
| `--framework NAME` | react, vue or svelte lifecycle rules |
| `--json` | output findings as JSON |
| `--window-only` | only check listeners on window and document |

## In CI
Running fizeb in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of fizeb on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: fizeb
  run: fizeb src/
```

## Configuration
Defaults can live in a `.fizebrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "framework": "vue",
  "json": true,
  "window_only": true
}
```

## Limits
Cleanup in helper functions is not traced. AbortController signals are recognised.
