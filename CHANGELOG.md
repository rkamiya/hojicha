# Changelog

Release files are published in [Releases](https://github.com/rkamiya/hojicha/releases).

## Unreleased

## [0.1.0] - 2026-12-10

### Added
- `hojicha` skill: runs roasters in parallel, gives each proposal a recommendation level, and writes the results to `review/hojicha/`. It never changes source code.
  - Compares against `origin/develop` by default.
  - `--roasters` runs only the named roasters.
  - Treats every subagent whose description contains 焙煎士（ロースター） as a roaster.
- Four roasters: `hierarchist`, `separatist`, `extensionist`, and `conformist`.
- README in Japanese (`README.md`) and English (`README.en.md`).

[0.1.0]: https://github.com/rkamiya/hojicha/releases/tag/v0.1.0
