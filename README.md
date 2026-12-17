# kufef

kufef validates locale identifiers for unit stats and reports problems in a stable, sortable format.

Unit stats checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unit stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kufef/releases) and [wiki](https://github.com/tahuq/kufef/wiki)

## Quick start

```sh
python -m kufef sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: plural rules vary: some languages have six plural forms; and separately, BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/tahuq/kufef
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] kufef locale=1 plural rules vary: some languages have six plural forms
[FIXABLE] kufef locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] kufef locale=3 script subtags like zh-Hant matter more than region for Chin
[WARN] kufef locale=4 fallback chains decide what a user sees when a translation i
[WARN] kufef locale=5 sorting order depends on locale, not on code point order
[FIXABLE] kufef locale=6 number formatting swaps comma and period between locales
[FIXABLE] kufef locale=7 plural rules vary: some languages have six plural forms
[OK] kufef locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] kufef locale=9 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
