# pupur

pupur is a Python utility that inspects color values for contrast ratio issues and returns a precise exit code.

pupur - contrast ratio for color values, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m pupur sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/pupur
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
pupur [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
pupur [note] color #2: alpha may be written as 0-1 or as a percentage
pupur [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
pupur [pass] color #4: named CSS colors differ slightly from X11 names with the sam
pupur [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
pupur [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
pupur [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
pupur [note] color #8: alpha may be written as 0-1 or as a percentage
pupur [repair] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- main: work in progress.
