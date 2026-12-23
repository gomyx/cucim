# rukit

rukit is a validator that detects Laravel `.env` keys read with `env()` outside config files.

## Why
When config is cached, `env()` calls outside `config/` return null. Code works in development and breaks after `php artisan config:cache` in production. The check lists every misplaced call.

## Install
```sh
composer global require rukit/rukit
```

## Usage
```sh
rukit app/
rukit --config-dir config .
```
```php
$report = \Rukit\Checker::env_outside_config("app");
foreach ($report->findings() as $f) {
    echo $f->line(), " ", $f->message(), PHP_EOL;
}
```
rukit exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `rukit app/` on a project that has the mistake:
```
app/Services/Mailer.php:19  env('MAIL_FROM') returns null once config is cached
```

## Options
| Flag | What it does |
|---|---|
| `--config-dir DIR` | folder where env() is allowed |
| `--json` | output findings as JSON |
| `--quiet` | only counts |

## In CI
Running rukit in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Point rukit at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: rukit
  run: rukit app/
```

## Configuration
Defaults can live in a `.rukit.toml` file at the repository root, which rukit reads before parsing flags.
```toml
config_dir = "config"
json = true
quiet = true
```

## Limits
Calls inside closures in config files are allowed.
