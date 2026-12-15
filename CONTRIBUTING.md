# Contributing

## Format and check

```bash
shfmt -l -w bin/* includes/*
npx prettier --write .
shellcheck -x -o all bin/* includes/shared
shfmt -d bin includes
```

## Commands and help

Each subcommand lives in its own `bin/wvm-<command>` script; shared helpers are in `includes/shared`. Every command supports `-h` and `--help`, and `wvm help` lists the available commands. Keep command help in sync with the implemented arguments and options.

## versions.csv

Columns are `version,source,mono,gecko32,gecko64`.

- Blank lines and lines starting with `#` are ignored.
- Every row must have exactly five comma-separated fields. Fields are trimmed and CRLF line endings are accepted.
- Version IDs start with a letter or digit and may contain letters, digits, `.`, `_`, and `-`; `..` is not allowed. `none`, `file`, and `help` are reserved, and duplicate IDs are rejected across both CSV files.
- `source` is an `https://` tarball URL or `git+https://`/`git+ssh://`, optionally followed by `#<ref>` for a branch or tag. Commit SHAs are not supported. Mono and gecko URLs must use `https://`.
- Tarballs must contain exactly one top-level directory, and both source forms must have a `configure` script at the top level.
- Git sources have no source tarball checksum; mono/gecko checksums are still verified unless `--skip-checksums` is used.
- Malformed rows are reported with their line number.
- `versions.local.csv` in the checkout root is loaded after `versions.csv` for local-only rows and is ignored by Git.

## Build behavior

- Builds run in `docker.io/library/archlinux:latest` (override with `--build-image`). The image and `pacman -Q` output are recorded in `install/wine-environment`.
- `--skip-checksums` skips tarball and mono/gecko verification. `--stop-after-configure`, `--stop-after-make`, and `--stop-after-install` stop early and keep the partial build.
- On failure the container is removed and the partial build stays in `wine/.<version>.build-*`. `wvm clean <version>` removes it.
- A successful build keeps only `install/`, `mono/`, `gecko/`, and `build.log`.
