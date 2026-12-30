<div align="center">

<img src="docs/banner.svg" alt="lymphoid — Same map, four encodings, four byte counts." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-c084fc?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-c084fc?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-c084fc?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-c084fc?style=flat-square)](https://novaterraventures.digital/lymphoid/)

**Same map, four encodings, four byte counts.**

Site: https://novaterraventures.digital/lymphoid/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Encodes the same two-entry map as JSON, TOML, CBOR and MessagePack and prints each size.

![lymphoid running in a terminal](docs/screenshot.png)

## What it does

- `cbor_bytes()` and `msgpack_bytes()` count the wire size of `{name: ada, score: -7}`.
- JSON and TOML come from `std.json.format_pretty` and `toml.format`.
- A test decodes the CBOR map back to its original values.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_valuematrix
json    34 B
toml    24 B
cbor    17 B
msgpack 17 B
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=0 passed=2 failed=0 skipped=0 refused=0 cached=2`

## Originality

The only Blood program that puts JSON, TOML, CBOR and MessagePack side by side by size.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/lymphoid/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
