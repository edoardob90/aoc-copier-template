# aoc-copier-template

A [Copier](https://copier.readthedocs.io/) template for scaffolding Advent of Code puzzle solutions.

## Usage

```bash
# Using uv (recommended)
uv run --with copier copier copy gh:edoardob90/aoc-copier-template .

# Or with copier installed globally
copier copy gh:edoardob90/aoc-copier-template .
```

The template will prompt for:

- **year**: Puzzle year, 2015 or later (default: the current year)
- **day**: Puzzle day, 1–25
- **year_dir**: Whether to create a year subdirectory (default: `false`)
- **puzzle_name**: Optional name for documentation
- **wolfram**: Whether to also create a Wolfram Language stub (default: `false`)

Non-interactive example:

```bash
copier copy gh:edoardob90/aoc-copier-template . --trust \
  --data year=2026 --data day=1 --data year_dir=true --data wolfram=false
```

## What it creates

```
[{year}/]{day:02d}/
├── {day}.py      # Python solution template
├── log.md        # Solving log, filled in by hand
├── {day}.wls     # Wolfram Language template (only with wolfram=true)
├── readme.md     # Puzzle description (auto-downloaded)
└── input.txt     # Puzzle input (auto-downloaded)
```

The `{year}/` level is created only with `year_dir=true`.

## Requirements

For automatic puzzle download, set your AoC session cookie:
```bash
export AOC_SESSION=your_session_cookie
```

Dependencies (handled by the template's post-copy task):

- `requests`
- `beautifulsoup4`
- `pypandoc`
- `advent-of-code-data`
- `click`
