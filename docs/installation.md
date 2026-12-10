# Installation and distribution

The main branch ships 0.1.1 under LGPL-3.0-only WITH LGPL-3.0-linking-exception, published to registries.

This guide describes version 0.1.1. Check the linked registry or release
for availability; a source manifest alone does not establish publication.

## JavaScript and Rust

Use Cargo for Rust and npm, pnpm, Yarn, or Bun for JavaScript. These JavaScript
package managers share the npm registry; each consumes the same package.
Deno can use `npm:@corbet-labs/cnumber`. The browser export bundles runtime
dependencies and needs no import map. Builds and release checks use the current stable Rust compiler; no older minimum
version is promised.

## Python and the command line

The pure Python package requires Python 3.10+ and is published on
[PyPI](https://pypi.org/project/cnumber/0.1.1/). Install it
with pip or uv in your Python environment:

```sh
python -m pip install cnumber==0.1.1
```

```sh
uv pip install cnumber==0.1.1
```

For a uv project, `uv add cnumber==0.1.1` adds the package to your dependencies.

After installation, functions can be called from Python or through either CLI
entrypoint:

```sh
cnumber --help
python -m cnumber --help
```

The CLI takes a function name and a JSON array of positional arguments or an
object of keyword arguments. Use `-` to read arguments from stdin. It writes
JSON to stdout; errors use stderr and a nonzero exit status.

For an isolated CLI environment, use `pipx install cnumber==0.1.1` or
`uv tool install cnumber==0.1.1`.

The wheel contains no native extensions and is platform independent. Release
evidence records the Python version and operating system actually exercised.

## JSR

The JSR package is [`@corbet-labs/cnumber`](https://jsr.io/@corbet-labs/cnumber). The automated
release route does not upload to JSR yet, so JSR can trail the other registries; use
the version on its package page:

```sh
deno add jsr:@corbet-labs/cnumber
```

## Typst

Check out the release tag `v0.1.1` of the source repository and copy `typst.toml`, `README.md`, `LICENSE`, `LICENSES`, `typst` and `tables`
into `typst/packages/local/cnumber/0.1.1` under your
[Typst data directory](https://github.com/typst/packages#local-packages):

| System | Data directory |
| --- | --- |
| Linux | `$XDG_DATA_HOME`, or `~/.local/share` |
| macOS | `~/Library/Application Support` |
| Windows | `%APPDATA%` |

```typst
#import "@local/cnumber:0.1.1": *
```

Those files are the package: its manifest, tables, source, and licenses. CI packs them with
`scripts/package-typst.py` and compiles an example against a fresh installation of that archive with Typst 0.15;
the archive is not a release file.
For the Typst web app, upload the extracted files and import the entrypoint
listed in `typst.toml` by its relative path.

## System package managers

These are language libraries, with a portable Python CLI. Homebrew, APT, RPM,
WinGet, Chocolatey, and Scoop are not additional registries for importing a
Rust crate or JavaScript module. Use their Python or Node runtime and the
language package manager above. No native system-package listing is claimed.
