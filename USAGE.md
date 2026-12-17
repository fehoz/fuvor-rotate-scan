# Using fuvor-rotate-scan

This usage guide shows how to run fuvor-rotate-scan on log files, from a one-off rotate scan check to a step in a CI job.

```sh
python -m fuvor-rotate-scan input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
