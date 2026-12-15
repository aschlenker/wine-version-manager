# Wine Version Manager

The 3rd rewrite of `wvm` builds WoW64 Wine (no 32bit runtime dependencies needed) in an Arch Linux Distrobox container and manages symlinking them into `/usr/local`, allowing you to easily switch between Wine versions.

## Requirements

- Linux x86_64
- `bash`, `git`, `wget`, `tar`, `sudo`, `awk`, `flock`
- [Distrobox](https://distrobox.it/#installation)

## Install

```bash
git clone https://github.com/aschlenker/wine-version-manager.git ~/.wvm
```

Add `~/.wvm/bin` to your `PATH`, for example in `~/.bashrc`:

```bash
export PATH="$HOME/.wvm/bin:$PATH"
```

Then open a new shell and run `wvm help`.

## Update

```bash
git -C ~/.wvm pull --rebase
```

## Usage

```bash
wvm ls                # available versions and local builds
wvm build 11.0        # build a version (this can take a while)
wvm use 11.0          # make it the active Wine
wvm current           # show the active version and build date
wvm use none          # deactivate Wine
```

Run `wvm help` to list all commands, or `wvm <command> --help` for details. `wvm use` asks for sudo to update links in `/usr/local`. Stop running Wine programs before switching versions.

Builds are installed under `~/.wvm/wine/<version>/`. Remove one with `wvm rm <version>`. An interrupted build shows up as "Partial" in `wvm ls`; remove it with `wvm clean <version>`.

### Per-project version

Put a version ID in a `.wine-version` file in your project, then run:

```bash
wvm use file
```

This reads `./.wine-version`, which is handy for scripts and repositories.

## Custom versions

Each row in `versions.csv` and `versions.local.csv` describes one build:

```
version,source,mono,gecko32,gecko64
```

`source` is either an `https://` tarball URL or `git+https://`/`git+ssh://`; append `#<branch-or-tag>` to pick a branch or tag. Mono and gecko URLs must use `https://`. To keep compatible mono/gecko packages, copy an existing row and change its version and source. Local-only rows go in `versions.local.csv`, which is loaded after `versions.csv`. Then build it like any other version:

```bash
wvm build custom-wine
```

For modified sources (patched tarballs or forks), use `--skip-checksums` to skip tarball and mono/gecko verification. Only build sources you trust.

Builds use `docker.io/library/archlinux:latest`; choose another image with:

```bash
wvm build --build-image 'docker.io/library/archlinux@sha256:...' 11.0
```

Packages in the build container are updated with `pacman -Syu`, so rebuilds are not bit-for-bit reproducible. Each build records its image and installed package versions in `wine/<version>/install/wine-environment`.
