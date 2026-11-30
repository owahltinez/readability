# Readability

A CLI tool that keeps code aligned with Google style conventions. It runs the
right linters, formatters, and type checkers for your project with sensible
defaults, and serves the official Google style guides in Markdown format. This
is ideal for AI agents or developers who want consistent code quality checks and
quick access to style conventions without browsing HTML pages.

## Features

*   **Linting & Formatting**: A `check` command that automatically detects and
    runs relevant tools (Ruff, Pyrefly, Biome, rumdl, tsc, gofmt, goimports, go
    vet, shfmt, shellcheck, rustfmt, and clippy) for your project.
*   **Predictable Ownership**: Every supported format has fixed tools, so
    configuration customizes checks without changing which formatter runs.
*   **Style Guides**: A `guide` command that fetches the latest Google style
    guides (Python, Shell, C++, Java, JS/TS, Go, etc.) converted to Markdown,
    and outlines, addresses, and searches them by section rather than serving
    200 KB to be read whole.
*   **Offline Mode**: Local caching of style guides for fast, offline access,
    kept fresh with a single `sync` command.

## Quick Start

You can run the tool directly without installing it using `uvx`:

```bash
# Check and fix formatting for the current directory
uvx --from readability-cli readability check . --fix

# Outline the Python style guide, then read one of its sections
uvx --from readability-cli readability guide python
uvx --from readability-cli readability guide python 2.2
```

## Installation

Install it as a global tool with `uv`:

```bash
# Install the readability tool
uv tool install readability-cli

# Use it anywhere
readability check .
readability guide python
```

### For Development

This project uses `uv` for dependency management:

```bash
# Clone the repository
git clone https://github.com/owahltinez/readability.git
cd readability

# Install dependencies and create a virtual environment
uv sync

# (Optional) Populate the local cache for offline use
uv run readability sync
```

## Checking and Formatting

The `check` command identifies and runs relevant linting and formatting tools
solely from file extensions. Configuration can customize the assigned tools,
but cannot opt another tool into a format:

```bash
# Run checks on the current directory
readability check .

# Check specific files or directories
readability check src/ tests/ main.py

# Automatically fix and format files
readability check . --fix

# Also apply fixes that may change behavior (implies --fix)
readability check . --unsafe
```

Fixes that may change a program's behavior or drop its comments are opt-in
through `--unsafe`, which every tool applies under its own name: Ruff's
`--unsafe-fixes` and Biome's `--unsafe`. Tools drawing no such distinction,
such as gofmt and goimports, are unaffected by it.

### Supported Formats

| Formats                                                          | Owners                                  | Project configuration                 |
| ---------------------------------------------------------------- | --------------------------------------- | ------------------------------------- |
| `.py`                                                            | Ruff lint/format; Pyrefly type checking | Ruff and Pyrefly native configuration |
| `.js`, `.jsx`, `.ts`, `.tsx`, `.json`, `.jsonc`, `.css`, `.html` | Biome                                   | `biome.json` or `biome.jsonc`         |
| `.md`                                                            | rumdl lint/format                       | rumdl or markdownlint configuration   |
| `.ts`, `.tsx`                                                    | tsc type checking                       | `tsconfig.json`, required             |
| `.go`                                                            | gofmt, goimports; go vet                | `go.mod`, required by go vet          |
| `.sh`, `.bash`                                                   | shfmt format; shellcheck lint           | None                                  |
| `.rs`                                                            | rustfmt; clippy lint                    | `Cargo.toml`, required by clippy      |

YAML, SCSS, JSONL, and extensions not listed above are unsupported.
An unsupported-only path reports that nothing was checked and exits
successfully.

Biome first checks a project's `node_modules/.bin`. Ruff, Pyrefly, rumdl, and
Biome then use `PATH`, followed by `uvx` for Ruff, Pyrefly, and rumdl or `npx`
for Biome. The runners cache downloads, so subsequent runs work offline. Gofmt,
goimports, Go itself, for go vet, and Cargo, for clippy, must be available on
`PATH`.

That keeps this package at ~4 MB rather than the ~54 MB it would take to carry
Ruff and Pyrefly itself — a cost that would fall on everyone using only `guide`.
An installed copy always wins over a fetched one, so a project that pinned a
version is linted against the rules it chose.

Fetched tools carry a minimum version, enough to understand the bundled
configurations, and no maximum. A ceiling would freeze anyone who installed
nothing at whatever was current when this package shipped, and tie its releases
to Ruff's — which has published seventeen minor series, roughly one every six
weeks. If you need a fixed version, install it: an installed tool always wins
over a fetched one. Installed Ruff must be 0.16 or later, and installed Biome
2.6.9 or later.

rumdl is the exception, pinned to 0.3.9: it has one maintainer and releases
almost daily, and a formatter's output should change only when this package
does. An installed rumdl still wins.

Set `UV_OFFLINE=1` to forbid fetching. A tool that then cannot be reached fails
the run rather than passing it.

Ruff, Pyrefly, Biome, and rumdl ship with bundled configurations, so they run on
every file they own without project setup. Gofmt and goimports run on `.go`
files even when there is no `go.mod`.

Tsc, go vet, and clippy have no bundled configuration, since none can check a
file without its project's imports. They run only inside a `tsconfig.json`
project, a Go module, or a Cargo package, and check that whole project or
package rather than the named files. Clippy denies warnings, so any lint fails
the check; `--fix` applies its machine-applicable suggestions, even to
uncommitted files. Tsc comes from the nearest `node_modules/.bin`, searching
upward as Node does, then `PATH`; it is never fetched, so a project whose
dependencies are not installed reports it as not installed.

A tool that could not be reached at all is never skipped quietly:

```bash
# Some tools ran, so the result stands, but coverage was partial
$ readability check src/
Warning: not installed, so not run: pyrefly.
No findings in 1 path(s) (ruff).

# Nothing ran, so there is no result to report
$ readability check src/
Error: Every tool for 1 path(s) is missing, so nothing was verified.
```

That second case needs neither the tool nor a runner to be present, which is the
state a container image is usually in.

`check` exits non-zero on findings, tool failures, and when every applicable
tool is absent, so it can gate CI without a clean exit meaning required tools
were missing. If no tool applies to the requested paths, it reports that fact
and exits successfully.

### Python API

Use `check_paths` to run the same checks without the command's status messages
or exit-code decisions:

```python
from pathlib import Path

from readability.checking import check_paths

report = check_paths(["src", Path("tests")], project_root=Path.cwd())
if report.findings or report.failed or not report.ran:
    handle_failed_check(report)
```

The returned `CheckReport` records only whether findings occurred and which
tools ran, were skipped, or failed. Detailed tool findings are still written as
each tool runs. Every path is validated before any tool runs, and a missing one
raises `FileNotFoundError` rather than being misreported as a finding. Relative
paths remain relative to the process working directory. `project_root` bounds
configuration discovery, locates project-local tool installs, and roots
ignore-file discovery. Because it bounds discovery, a caller that passes one
gets the same verdict for the same files wherever they sit, which is what makes
the result usable as a baseline. It defaults to the repository the process is
in, so the command agrees with the tools rather than with the directory the
caller happened to be standing in.

### Configuring Formats

Ruff and Pyrefly defaults follow the
[Google Python style guide](https://google.github.io/styleguide/pyguide.html):
80-column lines, Google docstrings, one import per line sorted as isort's
`google` profile does, best-practice lint rules (bugbear, pyupgrade, simplify,
comprehensions, and Ruff-specific rules), and full type checking. The Biome
default applies the 80-column lines and two-space indentation of the
[Google JavaScript style guide](https://google.github.io/styleguide/jsguide.html)
and enables Biome's recommended lint rules. Project `biome.json` and
`biome.jsonc` files replace those bundled defaults for Biome-owned formats.
The rumdl default follows the
[Google Markdown style guide](https://google.github.io/styleguide/docguide/style.html):
ATX headings, `*` bullets and real numbering with text indented to column 4,
fenced code blocks, aligned tables, and prose rewrapped at 80 columns. Code
blocks, tables, and headings are never rewrapped, and code inside a block is
left alone.

For Python, add `[tool.ruff]` or `[tool.pyrefly]` to `pyproject.toml`, or use
`ruff.toml`, `.ruff.toml`, or `pyrefly.toml`. For Markdown, use `.rumdl.toml`,
`rumdl.toml`, `.config/rumdl.toml`, `[tool.rumdl]`, or a markdownlint
configuration file. Ruff, Pyrefly, Biome, and rumdl load their native project
configurations in place of bundled defaults. Readability does not interpret
EditorConfig itself; a canonical tool such as Biome may opt into it through that
tool's native configuration. Neither gofmt nor goimports has project settings.
The bundled Biome file requires Biome 2.6.9 or later; earlier releases panic on
it.

Configuration is found per file, in the file's own directory and then its
ancestors, which is where each canonical tool looks. A package keeping its
settings in a subdirectory is checked against them however it is reached:

```bash
# Uses web/biome.json, not the bundled default
readability check web/app.ts

# Uses the repository root's [tool.ruff], not the bundled default
cd pkg && readability check module.py

# pkg/ is checked against pkg/pyproject.toml, the rest against the defaults
readability check .
```

A tool is only told which configuration to use when the file has none, because
each one resolves its own hierarchy: a single Ruff invocation over two packages
declaring different line lengths reports each against its own. So a mixed tree
needs no choosing between configurations, and the bundled default never
overrides one the project declared.

Discovery is per tool, so configuring one leaves the others on their bundled
defaults. It is also bounded, by the repository the command runs in, or by
`project_root` when calling `check_paths` directly. Configuration outside that
boundary is not read, so the same paths get the same answer wherever the
repository sits.

## Style Guides

The `guide` command reads a Google style guide, using the local cache when
available. It has four forms:

```bash
# Which languages have a guide, and which are cached
readability guide

# The outline of one: every heading, a few KB where the guide is 200
readability guide python

# One section, by index, heading text, or a parent-scoped path
readability guide cpp 10.4
readability guide shell "Function Comments"
readability guide python "Imports > Decision"

# The whole guide, for grepping or when you really do want all of it
readability guide cpp --full
readability guide python --full | grep -i f-string
```

A guide can exceed 200 KB, so the outline is what a bare invocation prints:
listing the sections and fetching the one you need beats reading the lot.
Nothing is written to disk, which is what a coding agent should do rather than
redirecting a guide into the repository it is working on — use a shell redirect
if you do want a copy.

`REF` and `--full` cannot be combined; that is refused rather than resolved by a
precedence rule you would have to know.

### Navigating a Guide

The outline gives each section an index to fetch it by, and flags the ones large
enough to be worth knowing about first:

```bash
$ readability guide cpp
Google C++ Style Guide
  1  Background
    1.1  Goals of the Style Guide
  2  C++ Version
  3  Header Files  (1.7k words)
    3.1  Self-contained Headers
    ...
# 140 sections · print one:  readability guide cpp 4.5.1
```

Sizes appear only at 1200 words and above — the 4% of sections expensive enough
that you would want warning. They include subsections, since that is what the
reference returns. The trailing line goes to stderr, so it never contaminates a
piped outline.

A section reference can be any of the following:

| Reference                                   | Example                |
| ------------------------------------------- | ---------------------- |
| Section index, as shown by the outline      | `2.2.4`                |
| Heading text, case-insensitive, or its slug | `"function comments"`  |
| A parent-scoped path, spaces around the `>` | `"Imports > Decision"` |

Whole matches are preferred; a reference that matches nothing in full is retried
as a substring of the heading text.

Three of the shipped guides — Python, JavaScript, and Java — number their own
sections, and those numbers are the index. A rule cited from the outline then
matches the published guide exactly, including where the guide skips a number:
the Python guide has no 2.15 at all, so its 2.16 is listed as 2.16 rather than
renumbered. The other eleven guides number nothing, so their index comes from
each heading's position in the tree.

Either way the index is unique, which is what makes a repeated heading
addressable — `Definition`, `Pros`, `Cons`, and `Decision` appear under every
rule in the Python guide. For a reference stored and used later, prefer a
printed section number or the heading text over a positional index, since
positional indices shift when an unnumbered guide is re-synced.

A reference that matches several headings is reported rather than guessed at,
listing every candidate on stderr:

```bash
$ readability guide python Decision
Error: 'Decision' matches 19 headings in the 'python' guide. Repeat with one of:
  2.1.4 (Python Language Rules > Lint > Decision)
  2.2.4 (Python Language Rules > Imports > Decision)
  ...
```

### When a Reference Misses

A guide discusses plenty that no heading is named after, so a reference that
matches nothing is usually a vocabulary mismatch rather than a mistake. The
sections that mention the words are reported, which turns the miss into the next
command:

```bash
$ readability guide python f-string
Error: Found no heading matching 'f-string' in the 'python' guide.
It appears in these sections:
  3.10  Python Style Rules > Strings
  3.10.1  Python Style Rules > Strings > Logging
```

This locates a rule; it does not search text. For that, pipe `--full` to `grep`,
which you already know and which brings its own `-i`, `-A`, `-c` and the rest:

```bash
readability guide python --full | grep -in -A2 "f-string"
```

Content goes to stdout and diagnostics to stderr, so every form is safe to pipe.
Headings inside fenced code blocks are ignored, which matters for the Shell and
Python guides where `#` starts a comment.

### Supported Languages

Run `readability guide` with no language for the full list and which guides are
cached:

```bash
$ readability guide
Supported languages and their aliases:
  - r [cached]
  - c++, cpp [cached]
  - c#, csharp [cached]
  - docguide, markdown [cached]
  - go [cached]
  - css, html [cached]
  - java [cached]
  - javascript, js [cached]
  - json [cached]
  - objc, objective-c [cached]
  - python [cached]
  - shell [cached]
  - ts, typescript [cached]
  - vim [cached]
```

Refresh the cache with `sync`, which takes languages or refetches everything.
It fetches and converts HTML, so it needs the `sync` extra; the bundled guides
are already converted, and every other command reads those:

```bash
pip install 'readability-cli[sync]'

# Refetch one guide, or a few
readability sync python shell

# Refetch all of them
readability sync
```

### Offline Mode

The tool stores local copies of the style guides in the
`readability/guides/` directory and
the `guide` command uses these local files when they exist. The bundled copies
are automatically synchronized weekly from the official
[Google Style Guides](https://google.github.io/styleguide/) repository via
GitHub Actions, so upgrading the package is usually enough. To refresh a local
cache yourself, install the `sync` extra and run the `sync` command.

You can override the default guide directory by setting the
`READABILITY_CACHE` environment variable. This is useful if you want to store
the guides in a specific location or share them across different installations:

```bash
export READABILITY_CACHE=/path/to/my/guides
readability guide python
```

## Development

Run tests with `pytest`:

```bash
uv run pytest
```

Check code style with `ruff`:

```bash
uv run ruff check .
uv run ruff format .
```

### Releasing

Releases are published to PyPI as
[`readability-cli`](https://pypi.org/project/readability-cli/) via trusted
publishing: pushing a `v*` tag triggers the `publish.yml` GitHub Actions
workflow, which builds the package with `uv build` and uploads it.

```bash
# 1. Bump the version in pyproject.toml, commit, and push
# 2. Tag the release and push the tag
git tag v0.4.1
git push origin v0.4.1
```
