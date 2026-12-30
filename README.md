# SeqKit

SeqKit turns FASTA and FASTQ files into sequence summaries, selected records and plots, and provides lightweight BAM inspection.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `seqkit` · `2.14.0-r1` · [Upstream](https://bioinf.shenwei.me/seqkit/) · [TAFFISH Hub](https://taffish.github.io/en/apps/seqkit/2.14.0-r1/)

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**SeqKit 2.14.0** provides the `seqkit` executable. Choose a subcommand after it, as in `seqkit stats`. External aligners and SAMtools are separate tools.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

```sh
taf update
taf install seqkit 2.14.0-r1
```

## Quick Start

Put a FASTA file named `reads.fa` and a gzip-compressed FASTQ file named `reads.fq.gz` in your working directory. Run this command there to compare the two files:

```sh
taf-seqkit-v2.14.0-r1 seqkit stats reads.fa reads.fq.gz
```

Read the table in your terminal. Each row summarizes one input file, including the number of sequences and their lengths. This command writes to standard output; there is no report file to open.

## Usage

This package runs individual SeqKit commands, not a workflow or alignment suite. Include `seqkit` before the subcommand. The launcher uses automatic command mode, so `taf-seqkit stats` can look for a separate executable named `stats` in the container.

### Convert, select or split sequences

These are independent examples. Use a writable working directory and choose fresh output names: most `-o` commands can overwrite files.

```sh
taf-seqkit-v2.14.0-r1 seqkit fq2fa reads.fq.gz -o converted.fa
taf-seqkit-v2.14.0-r1 seqkit grep -f ids.txt sequences.fa -o selected.fa
taf-seqkit-v2.14.0-r1 seqkit split2 -s 1000 -W 4 -O parts reads.fa
taf-seqkit-v2.14.0-r1 seqkit fx2tab -f reads.fq.gz -o records.tsv
```

### Extract a region

`faidx` writes an index next to `genome.fa` if one is missing. For a read-only reference, prepare a matching index first or copy the reference to writable storage. `faidx -U` requires a writable index directory.

```sh
taf-seqkit-v2.14.0-r1 seqkit faidx genome.fa chr1:1000-2000 -o region.fa
```

The selected region goes to `region.fa`.

### Plot sequence lengths

Choose one backend and run its command from a writable directory containing `reads.fa`. Use a new output path to keep an existing plot. Open `lengths.png` on the host, or change the extension to `.pdf` or `.svg`.

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-seqkit-v2.14.0-r1 seqkit watch -O lengths.png reads.fa
TAFFISH_CONTAINER_BACKEND=podman taf-seqkit-v2.14.0-r1 seqkit watch -O lengths.png reads.fa
TAFFISH_CONTAINER_BACKEND=apptainer taf-seqkit-v2.14.0-r1 seqkit watch -O lengths.png reads.fa
```

Apptainer requires Linux. Docker/Podman provide the container path on macOS.
No app-specific backend arguments, devices, ports or emulation settings are
needed for the native amd64 and arm64 images.

### Help and versions

`taf-seqkit` is the short command name. The examples use the versioned launcher to select this release. Its `--help` displays [the TAFFISH usage guide](docs/help.md), `--version` identifies the package and `--compile` shows the generated runner.

```sh
taf-seqkit-v2.14.0-r1 --help
taf-seqkit-v2.14.0-r1 --version
taf-seqkit-v2.14.0-r1 seqkit version
taf-seqkit-v2.14.0-r1 seqkit --help
```

`seqkit version` reports `seqkit v2.14.0`. You can also use `taf-seqkit -- --help` to pass `--help` to the default upstream command. See the [SeqKit manual](https://bioinf.shenwei.me/seqkit/usage/) for subcommand options. For structured guides, parameter descriptions and command previews where available, visit [SeqKit 2.14.0-r1 on TAFFISH Hub](https://taffish.github.io/en/apps/seqkit/2.14.0-r1/).

## Inputs and Outputs

Most commands read from standard input and write to standard output. Use `-o` for a named output when supported. Run in a directory visible to the container; [the installed help](docs/help.md) includes separate Docker, Podman and Apptainer examples for mounting external inputs read-only.

Supply your own FASTA, FASTQ, BAM, BED, GTF and reference files as needed.
SeqKit requires no database, model or taxonomy downloads. The package has no
personal or site-wide data installer, automatic data discovery or shared model cache.
Small built-in fonts remain inside the read-only image with their notices.
Administrators may share reference files read-only using normal backend binds;
the app does not change their ownership or permissions.

| Location | Runtime behavior |
| --- | --- |
| `/opt/seqkit`, executable, fonts/notices | Read-only installation; no runtime writes |
| Working directory / explicit output | Actual host bind; output ownership follows the invoking user in validated ordinary-user tests |
| Input FASTA sidecar | `faidx` creates `file.fa.fai`, or `file.fa.seqkit.fai` with `-f`; a matching existing index can be reused read-only |
| `/tmp` | Scratch only; smoke creates a unique private directory and removes it on exit |
| stdout/stderr | Sequences/reports and diagnostics; BAM `-s` uses stderr |

Normal analysis runs without background downloads. The optional `seqkit version -u` update check needs HTTPS. The image includes a CA bundle for this check, which is outside the offline smoke tests.

## Technical Details

- TAFFISH package: `seqkit 2.14.0-r1`; command: `taf-seqkit`.
- Upstream/runtime: `v2.14.0` / `seqkit v2.14.0`.
- Image: `ghcr.io/taffish/seqkit:2.14.0-r1`.
- Native container platforms: `linux/amd64`, `linux/arm64`.

<details>
<summary>Subcommands, compression, plotting and shell hooks</summary>

The complete official static binary is retained, including all 41 subcommands:
FASTA/Q statistics, sequence edits and transforms, selection, motif search,
translation, sampling, splitting, checksums, compression, BAM inspection,
`watch`, `scat` and `sana`. Compressed I/O uses embedded Go libraries, including
gzip, BGZF input, xz, zstd, bzip2 and LZ4. No separate compressor is required.
PNG/PDF/SVG rendering and the necessary fonts are embedded; it does not invoke
an external viewer or require an X server.

Bash is retained because BAM `--exec-before` / `--exec-after` run shell commands
inside the container. This does not supply arbitrary commands named by the user:
Samtools, aligners and other analysis suites are not bundled. SeqKit BAM support
is not a replacement for those tools. BAM `-s` statistics are written to stderr.

The official source, installation documentation, command registry and linked
tutorials were checked for optional UI/plugins/companions. `watch` is a terminal
histogram or static plot; `scat` watches sequence files. Neither is a browser or
desktop GUI. The linked sandbox.bio tutorial is an external learning site, not
an installable SeqKit UI component. No GUI service, noVNC stack, port forwarding
or GPU integration is applicable to this package.

</details>

<details>
<summary>Release assets, checksums and embedded dependencies</summary>

The Dockerfile uses the official release assets without changing SeqKit code:

| Asset | SHA256 |
| --- | --- |
| `seqkit_linux_amd64.tar.gz` | `3d664ffb48438d1fbd3f3cfc060c71d00368a26435f1c876944aea7fcdff86b5` |
| `seqkit_linux_arm64.tar.gz` | `f0f68f3b595c9fa2ef7185a93a6f16a83d7411f9027318e8987031b8646d56bf` |

Tag commit: `facf0f7120483f9e39725c66dd83f5f14e048afd`. Both official binaries
embed this revision, Go `1.27.0`, `CGO_ENABLED=0`, and **`vcs.modified=true`**.
The asset hashes fix exactly what is packaged; this is not a claim that the
binary was reproduced from a clean tag checkout. All 52 embedded module
versions/hashes match the fixed source's Go inventory. Original notices for the
54 declared modules, SeqKit, Go and fonts are retained under
`/opt/seqkit/share/licenses`; `/opt/seqkit/share/source.txt` records asset identity.
See [container and fixture notes](docker/README.md).

</details>

<details>
<summary>Packaging tests and backend results · 2026-09-25</summary>

`[smoke]` has 13 existence probes and nine independent modes: identity/all
subcommand help, basic FASTA/Q, search/indexing, conversion, all listed compressed
formats, 2.14 delta regressions, FASTQ edits/errors, terminal/static monitoring,
and BAM/shell hooks. This is packaging regression evidence, not an exhaustive
scientific benchmark or a large-data performance validation.

| Native platform / backend | Offline direct + read-only tests | Real wrapper / host outputs |
| --- | --- | --- |
| arm64 Docker | 46/46 PASS | 24/24 PASS |
| arm64 Podman | 46/46 PASS | 24/24 PASS |
| amd64 Docker (xjp) | 46/46 PASS | 24/24 PASS |
| amd64 Podman (xjp) | 46/46 PASS | 24/24 PASS |
| amd64 Apptainer (xjp) | 23/23 PASS, actual read-only SIF from the same OCI image | 24/24 PASS |

Each combined/individual existence probe and each manifest test ran independently,
offline, without production binds. Docker/Podman repeated the same commands with
a read-only root and only `/tmp` scratch. Wrapper checks used actual writable
host binds plus read-only input binds and ordinary-user ownership checks.
Local Podman transport/startup timeouts were preserved and retried without
changing the 120-second limit; all required commands ultimately passed against
the same final image identity. These results cover packaging tests only; publication,
Action, GHCR and Index checks are separate.

</details>

<details>
<summary>Build context, image size and maintenance</summary>

The build uses app-root context (`docker build -f docker/Dockerfile .`), matching
the unmodified fresh canonical Action. Build-time self-tests are limited to
version, help, static identity and a tiny sequence copy; rendering and full
regressions are runtime tests, not architecture-sensitive build gates.
The final image excludes downloader/development tooling and package caches from
the builder. Docker-reported sizes are 91.38 MiB (amd64) and 111.51 MiB (arm64);
the installed SeqKit tree is approximately 22/21 MiB. Package caches are empty
apart from directory metadata. No further obvious non-runtime bulk remains to
remove safely without discarding functionality or notices.
Never overwrite a published image tag/release to apply a fix.

</details>

## Troubleshooting

- **A path contains spaces.** Quote the argument for the generated shell as well, for example `taf-seqkit-v2.14.0-r1 seqkit stats '"input sequences.fa"'`.
- **File monitoring does not stop.** `scat` keeps watching for new files until interrupted. `scat -f` finishes after processing existing files. The app does not start a separate service.
- **BAM statistics appear to be missing.** `bam -s` sends its statistics to standard error, not standard output.

## License and Citation

TAFFISH packaging is licensed under Apache-2.0 and SeqKit under MIT. Embedded dependencies retain their own terms. The image includes the original notices in `/opt/seqkit/share/licenses`.

- [Repository](https://github.com/shenwei356/seqkit)
- [Manual](https://bioinf.shenwei.me/seqkit/usage/)
- [Release v2.14.0](https://github.com/shenwei356/seqkit/releases/tag/v2.14.0)
- Shen, Sipos and Zhao (2024), SeqKit2. DOI: `10.1002/imt2.191`.
- Shen et al. (2016), SeqKit. DOI: `10.1371/journal.pone.0163962`; PMID: `27706213`.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
