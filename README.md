# folut

Use folut when you want plural audit on locale identifiers to fail loudly in CI instead of quietly in production.

Plural audit checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about plural audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/folut/releases) and [wiki](https://github.com/tahuq/folut/wiki)

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, fallback chains decide what a user sees when a translation is missing.

## Quick start

```sh
python -m folut sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/tahuq/folut
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N locales |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order.

## Example run

```
[OK] folut locale=1 script subtags like zh-Hant matter more than region for Chin
[WARN] folut locale=2 fallback chains decide what a user sees when a translation i
[OK] folut locale=3 plural rules vary: some languages have six plural forms
[OK] folut locale=4 number formatting swaps comma and period between locales
[WARN] folut locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] folut locale=6 sorting order depends on locale, not on code point order
[WARN] folut locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] folut locale=8 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
