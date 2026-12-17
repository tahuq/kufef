# Using kufef

This usage guide shows how to run kufef on locale identifiers, from a one-off unit stats check to a step in a CI job.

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

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
