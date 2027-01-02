# BamTools

BamTools sorts, filters and summarizes BAM alignments and can convert them to SAM.

BamTools is developed by the [BamTools project](https://github.com/pezmaster31/bamtools). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `bamtools` · `2.5.3-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/bamtools/2.5.3-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/bamtools) and [GHCR](https://github.com/taffish/bamtools/pkgs/container/bamtools).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**BamTools 2.5.3** runs as `bamtools`. Put the operation after this name, as in `bamtools stats` or `bamtools sort`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install bamtools 2.5.3-r1
```

## Quick Start

Run from the directory containing a readable `input.bam`.

```sh
taf-bamtools-v2.5.3-r1 bamtools stats -in input.bam
```

Read the alignment statistics in the terminal. This command does not request an output BAM.

## Usage

Show TAFFISH app help:

```sh
taf-bamtools --help
```

Show upstream BamTools help and version:

```sh
taf-bamtools -- --help
taf-bamtools -- --version
```

Run BamTools subcommands:

```sh
taf-bamtools bamtools stats -in input.bam
taf-bamtools bamtools sort -in input.bam -out sorted.bam
taf-bamtools bamtools index -in sorted.bam
taf-bamtools bamtools convert -format sam -in input.bam -out output.sam
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as a command available inside the container image. BamTools subcommands
such as `stats`, `sort`, `index`, and `filter` are not separate executables;
they are subcommands of the `bamtools` executable. Use
`taf-bamtools bamtools <SUBCOMMAND> ...` for normal BamTools workflows.

Do not use:

```sh
taf-bamtools stats -in input.bam
```

`stats` is not a standalone executable in the container image.

When passing an upstream option through the default wrapper, use `--` so the
option is handled by BamTools instead of the TAFFISH wrapper:

```sh
taf-bamtools -- --version
taf-bamtools -- --help
```

### TAFFISH help

```sh
taf-bamtools-v2.5.3-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/bamtools/2.5.3-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

BamTools reads BAM alignments. Statistics and headers can be viewed in the terminal, while the file examples produce a sorted BAM, a BAM index or a SAM text file.

## Technical Details

Release: [v2.5.3-r1](https://github.com/taffish/bamtools/tree/v2.5.3-r1) · [Package manifest](https://github.com/taffish/bamtools/blob/580ad7aa5e1e66b0eba2f075758195746db56b6f/taffish.toml) · Image: `ghcr.io/taffish/bamtools:2.5.3-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [BamTools](https://github.com/pezmaster31/bamtools), a
command-line toolkit for reading, writing, filtering, sorting, indexing, and
summarizing BAM alignment files.

This repository packages upstream BamTools 2.5.3 as a TAFFISH tool app. It
exposes upstream `bamtools` through a versioned TAFFISH entry point while
keeping the runtime environment inside a portable Debian 12 container image.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install bamtools
```

Install the exact release:

```sh
taf install bamtools 2.5.3-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: bamtools
command: taf-bamtools
version: 2.5.3-r1
kind: tool
image: ghcr.io/taffish/bamtools:2.5.3-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile`. It compiles BamTools
2.5.3 from the upstream GitHub release tarball in a builder stage, then copies
only the `bamtools` executable into a slim runtime image.

```text
bamtools
```

The TAFFISH metadata declares a Docker smoke check:

```text
exist: bamtools
test:  bamtools --help
test:  bamtools --version 2>&1 | grep -F 'bamtools 2.5.3' >/dev/null
```

During TAFFISH Hub indexing, this smoke metadata is used to verify that the
published image can be inspected, that the upstream executable is available,
and that the packaged BamTools command reports version 2.5.3.

The builder stage uses `ca-certificates` and `curl` only to fetch the upstream
source tarball over HTTPS. The final runtime image does not keep those build
tools.

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
taf compile -- --help
taf compile -- bamtools --help
taf publish --release --dry-run
docker build --check -f docker/Dockerfile .
docker build -t ghcr.io/taffish/bamtools:2.5.3-r1 -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/bamtools:2.5.3-r1 bamtools --help
docker run --rm ghcr.io/taffish/bamtools:2.5.3-r1 bamtools --version
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

### Upstream

- Project: BamTools
- Homepage: <https://github.com/pezmaster31/bamtools/wiki>
- Source: <https://github.com/pezmaster31/bamtools>
- Release tags: <https://github.com/pezmaster31/bamtools/tags>
- Debian package: <https://packages.debian.org/bookworm/bamtools>
- Upstream license: MIT

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. BamTools and the
Debian packages installed in the container are distributed under their own
upstream licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
