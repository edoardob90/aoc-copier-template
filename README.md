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

- **year**: Puzzle year (2015-2025)
- **day**: Puzzle day (1-25)
- **year_dir**: Whether to create a year subdirectory
- **puzzle_name**: Optional name for documentation

## What it creates

```
{year}/{day:02d}/
├── {day}.py      # Python solution template
├── {day}.wls     # Wolfram Language template
├── readme.md     # Puzzle description (auto-downloaded)
└── input.txt     # Puzzle input (auto-downloaded)
```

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
