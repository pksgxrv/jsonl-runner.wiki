Welcome to the jsonl-runner wiki!
# jsonl-runner Wiki

Internal docs for `jsonl-runner` — things that don't fit in the README.

## Getting Started

Clone the repo, install dependencies, then run the main entry point.
If something breaks on first run, check the config section below.

## Usage

Most day-to-day use is through the CLI / main module.
Flags and arguments are documented in `--help`; the README has a quick demo.

## Configuration

Config is read from the project root. Defaults work for local dev;
override per-environment as needed. See the example file in the repo.

## Development

- Run tests before pushing: `pytest -q` (or the stack's equivalent)
- Keep commits small and focused
- Open an issue before big refactors

## FAQ

**Why does X exist?** — usually historical; feel free to clean up.

**Where do logs go?** — stdout in dev, file-based in production.
