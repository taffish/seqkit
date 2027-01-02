# SeqKit

SeqKit turns FASTA and FASTQ files into sequence summaries, selected records and plots, and provides lightweight BAM inspection.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `seqkit` · `2.15.0-r1` · [Upstream](https://bioinf.shenwei.me/seqkit/) · [TAFFISH Hub](https://taffish.github.io/en/apps/seqkit/2.15.0-r1/)

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**SeqKit 2.15.0** provides the `seqkit` executable and 42 subcommands. Choose a subcommand after it, as in `seqkit stats`. Use `seqkit --help` for the full list. New in this release, `mergepe` interleaves two files of matching records. External aligners and SAMtools are separate tools.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

```sh
taf update
taf install seqkit 2.15.0-r1
```

## Quick Start

Put a FASTA file named `reads.fa` and a gzip-compressed FASTQ file named `reads.fq.gz` in your working directory. Run the following command there to compare the two files.

```sh
taf-seqkit-v2.15.0-r1 seqkit stats reads.fa reads.fq.gz
```

Read the table in your terminal. Each row summarizes one input file, including the number of sequences and their lengths. The table goes to standard output.

## Usage

This package runs individual SeqKit commands. Include `seqkit` before the subcommand. The launcher uses automatic command mode, so `taf-seqkit stats` can look for a separate executable named `stats` in the container.

### Convert, select or split sequences

These examples are independent. Use a writable working directory and fresh output names. Most `-o` commands can overwrite files. List one ID per line in `ids.txt`.

```sh
taf-seqkit-v2.15.0-r1 seqkit fq2fa reads.fq.gz -o converted.fa
taf-seqkit-v2.15.0-r1 seqkit grep -f ids.txt sequences.fa -o selected.fa
taf-seqkit-v2.15.0-r1 seqkit split2 -s 1000 -W 4 -O parts reads.fa
taf-seqkit-v2.15.0-r1 seqkit fx2tab -f reads.fq.gz -o records.tsv
```

### Interleave two files

Use FASTA or FASTQ files with the same format and matching IDs in the same order.

```sh
taf-seqkit-v2.15.0-r1 seqkit mergepe -1 R1.fq -2 R2.fq -s -o interleaved.fq
```

The output alternates records from the first and second inputs. The `-s` flag adds `/1` and `/2` suffixes. A mismatch later in the files can leave a partial output and a nonzero exit status. Check the status, correct the input order and retry with a new output.

### Extract a region

`faidx` writes an index next to `genome.fa` if one is missing. For a read-only reference, prepare a matching index first or copy the reference to writable storage. `faidx -U` requires a writable index directory.

```sh
taf-seqkit-v2.15.0-r1 seqkit faidx genome.fa chr1:1000-2000 -o region.fa
```

The selected region goes to `region.fa`. Missing IDs can cause a nonzero exit after other results have already been written. Check each requested ID and the exit status before using the output.

For indexed access use plain or BGZF input. To convert ordinary gzip, write a new file ending in `.gz` with `seqkit seq`. By default `faidx` writes a text `.fai` for FASTA and a compact `.fai.bin` for FASTQ. Text indexes keep the first occurrence of a duplicate ID. Compact indexes keep all occurrences. The full-header option `-f` uses `.seqkit.fai`. A BGZF text index also requires `.gzi`.

After editing or recompressing the input, rebuild on a writable copy with `faidx -U` and the same indexing options. A stale `.fai` can return new data under an old ID and exit 0, even when the file size is unchanged. Copy all matching sidecars with the input before mounting it read-only.

### Plot sequence lengths

Choose one backend and run its command from a writable directory containing `reads.fa`. Use a new output path to keep an existing plot. Open `lengths.png` on the host, or change the extension to `.pdf` or `.svg`.

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-seqkit-v2.15.0-r1 seqkit watch -O lengths.png reads.fa
TAFFISH_CONTAINER_BACKEND=podman taf-seqkit-v2.15.0-r1 seqkit watch -O lengths.png reads.fa
TAFFISH_CONTAINER_BACKEND=apptainer taf-seqkit-v2.15.0-r1 seqkit watch -O lengths.png reads.fa
```

Apptainer requires Linux. Docker/Podman provide the container path on macOS.
No app-specific backend arguments, devices, ports or emulation settings are
needed for the native amd64 and arm64 images.

### Help and versions

`taf-seqkit` is the short command name. The examples use the versioned launcher to select this release. Its `--help` displays [the TAFFISH usage guide](docs/help.md), `--version` identifies the package and `--compile` shows the generated runner.

```sh
taf-seqkit-v2.15.0-r1 --help
taf-seqkit-v2.15.0-r1 --version
taf-seqkit-v2.15.0-r1 seqkit version
taf-seqkit-v2.15.0-r1 seqkit --help
```

`seqkit version` reports `seqkit v2.15.0`. You can also use `taf-seqkit -- --help` to pass `--help` to the default upstream command. See the [SeqKit manual](https://bioinf.shenwei.me/seqkit/usage/) for subcommand options. For structured guides, parameter descriptions and command previews where available, visit [SeqKit 2.15.0-r1 on TAFFISH Hub](https://taffish.github.io/en/apps/seqkit/2.15.0-r1/).

## Inputs and Outputs

Most commands read from standard input and write to standard output. Use `-o` for a named output when supported. Run in a directory visible to the container. [The installed help](docs/help.md) includes separate Docker, Podman and Apptainer examples for mounting external inputs read-only.

Use one stdin source at a time. FASTA and FASTQ outputs ending in `.gz`, `.bgz` or `.bgzf` now use BGZF by default. Use `--out-gzip` with `.gz` for ordinary gzip. The `.bgz` and `.bgzf` suffixes still select BGZF. Sequence data on stdout remains uncompressed.

**Protect the original files.** Work on copies. Existing outputs, plots and matching files in output directories can be replaced. Shell output redirection can truncate a file before the command starts. With `seq --skip-file-check`, using a hard link or symbolic link to the input as the output can empty the original input and still exit 0. Keep the default checks enabled and use new paths.

**Never write to the file feeding stdin.** When you redirect a host file to stdin for `seqkit seq` in Docker or Podman, the container can receive a pipe. If `-o` points to that same file, the default check can miss the match. SeqKit can overwrite or empty the original input and exit 0, even without shell output redirection. Keep a backup, write to a new, physically separate file and verify the contents of both files.

**Check restored files inside Podman on macOS.** If a container empties a shared file and you immediately restore it in place on the host, `seqkit seq` may still see an empty input. It can write an empty result to a new file and exit 0 even though the restored host file is intact. Make a new input file from a verified backup and choose a new output file. Check the input inside the container and verify the actual output. Do not rely on a fixed delay.

**Keep `rmdup` outputs separate.** If two or more outputs share standard output, the stream can close early and `rmdup` may exit with status 255. When the main result goes to standard output, `--dup-num-file -` or `--dup-seqs-file -` can leave only the duplicate counts and IDs or the discarded records. Using both options with `-` can leave a newly created `--out-file` empty, with only the counts and IDs on standard output. Give each output its own new file. Check the exit status and verify all outputs before using them.

Review stderr and compare input and output counts. With corrupt input, `stats --skip-err` can return 0 with incomplete results. Repair the input and rerun without that option. For exact duplicate removal, omit the approximate Bloom filter option `rmdup -b`, which can discard unique records. Length suffixes in `head` and `split2` are decimal (`1K` means 1000). With FASTQ input, `seq -w` wraps both sequence and quality lines. `replace -s` rejects longer replacements.

Supply your own FASTA, FASTQ, BAM, BED, GTF and reference files as needed.
SeqKit requires no database, model or taxonomy downloads. The package has no
personal or site-wide data installer, automatic data discovery or shared model cache.
Small built-in fonts remain inside the read-only image with their notices.
Administrators may share reference files using read-only backend binds.
The app does not change their ownership or permissions.

| Location | Runtime behavior |
| --- | --- |
| `/opt/seqkit`, executable, fonts/notices | Read-only installation; no runtime writes |
| Working directory / explicit output | Actual host bind; output ownership follows the invoking user in validated ordinary-user tests |
| Input directory | `faidx`, indexed `subseq` and two-pass `sort`, `shuffle` or `split` may create indexes beside input files. Check for `.fai`, `.fai.bin`, `.seqkit.fai` and `.gzi`. |
| Temporary directory | Container scratch can disappear on exit, even when `-k` keeps intermediate files. Set `TMPDIR` inside the container to a separate writable mount if those files must persist. |
| Shell completion | Use `genautocomplete --file` with a fresh file under the working directory. The default destination is under the container home. |
| stdout and stderr | Most commands send results to stdout and diagnostics to stderr. BAM `-s` sends statistics to stderr. |

Normal analysis runs offline. The optional `seqkit version -u` update check uses HTTPS to reach GitHub. The image includes a CA bundle for this check.

## Technical Details

- TAFFISH package: `seqkit 2.15.0-r1`; command: `taf-seqkit`.
- Upstream/runtime: `v2.15.0` / `seqkit v2.15.0`.
- Image: `ghcr.io/taffish/seqkit:2.15.0-r1`.
- Native container platforms: `linux/amd64`, `linux/arm64`.

<details>
<summary>Subcommands, compression, plotting and shell hooks</summary>

The unmodified static binary includes all 42 subcommands, including `mergepe`, `watch`, `scat` and `sana`. Embedded Go libraries support gzip, BGZF, xz, zstd, bzip2 and LZ4. PNG, PDF and SVG rendering uses built-in fonts. Open the files on the host.

BAM `--exec-before` and `--exec-after` execute Bash commands inside the container. Use trusted commands only. For BAM report pipelines, YAML stage order affects which records reach later stages. Give each stage a separate output path.

`watch` provides a terminal histogram or a static plot. `scat` watches sequence files. The optional sandbox.bio tutorial is a separate web service. Running SeqKit requires no GUI server, GPU, port forwarding or external viewer.

</details>

<details>
<summary>Release assets, checksums and embedded dependencies</summary>

The Dockerfile uses the official release assets without changing SeqKit code:

| Asset | SHA256 |
| --- | --- |
| `seqkit_linux_amd64.tar.gz` | `4a01f87d90b03d92af1c138195a6c39cc3d6384c9b2451bda6687f1210f38ed1` |
| `seqkit_linux_arm64.tar.gz` | `5590bab262089c4d4393f04ee9c3bd3d8495631f8621a24cf33376c7c2158d29` |

The release tag points to `bf3aa42d05d3e3bcc576c79961ce2dbc110c51e8`. Both binaries embed this commit, Go `1.27.5`, `CGO_ENABLED=0` and `vcs.modified=false`. Their embedded Go module version is `v2.14.1-0.20261231115037-bf3aa42d05d3`. The upstream command reports `seqkit v2.15.0`. The image uses the published assets directly.

All 51 linked dependencies match the source inventory by module name, version and Go checksum. The image retains the notices for all 53 declared modules, SeqKit, Go, the fonts and the CA bundle under `/opt/seqkit/share/licenses`. See [container and fixture notes](docker/README.md). The asset identity is in `/opt/seqkit/share/source.txt`.

</details>

<details>
<summary>Packaging tests and backend results · 2027-01-01</summary>

Each offline run used a fresh container or read-only SIF for one combined check of 13 commands and for each of ten tests. The tests cover program identity and help, FASTA and FASTQ, search and indexing, conversion, compression, earlier regressions, record editing, monitoring, BAM shell hooks and the new interleaving and indexing behavior.

| Native platform and backend | Offline checks | Installed launcher checks |
| --- | --- | --- |
| arm64 Docker | 22/22 | 43/43 |
| arm64 Podman | 22/22 | 43/43 |
| amd64 Docker | 22/22 | 43/43 |
| amd64 Podman | 22/22 | 43/43 |
| amd64 Apptainer | 11/11 | 43/43 |

Docker and Podman repeated all 11 checks with a read-only root, an unprivileged user and private scratch space. Apptainer used a read-only SIF made from the same amd64 image. The launcher checks used writable working directories and read-only input mounts. Additional tests compared failures and recovery with the unmodified upstream binary on amd64 Docker. These small synthetic cases verify packaging behavior. Performance and scientific accuracy require separate evaluation.

</details>

<details>
<summary>Build context, image size and maintenance</summary>

Use the repository root as the build context (`docker build -f docker/Dockerfile .`). The standard TAFFISH Action is unchanged. Build-time checks cover identity, help, static linking and a tiny file copy. Rendering and full regressions run separately.

The final image omits download tools and build caches. Docker reported 92.15 MiB for amd64 and 112.25 MiB for arm64. The installed SeqKit tree used about 21 MiB and 20 MiB, respectively. Fixes require a new package revision.

</details>

## Troubleshooting

- **A path contains spaces.** Quote the argument for the generated shell as well, for example `taf-seqkit-v2.15.0-r1 seqkit stats '"input sequences.fa"'`.
- **File monitoring does not stop.** `scat` keeps watching for new files until interrupted. `scat -f` finishes after processing existing files. The app does not start a separate service.
- **BAM statistics appear to be missing.** `bam -s` sends its statistics to standard error, not standard output.

## License and Citation

TAFFISH packaging is licensed under Apache-2.0 and SeqKit under MIT. Embedded dependencies retain their own terms. The image includes the original notices in `/opt/seqkit/share/licenses`.

[SVGo](https://github.com/ajstarks/svgo) by ajstarks is included unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Freetype-Go](https://github.com/golang/freetype) is by The Freetype-Go Authors. Portions of this software are copyright (C) 1996-2010 The FreeType Project (www.freetype.org). All rights reserved.

- [Repository](https://github.com/shenwei356/seqkit)
- [Manual](https://bioinf.shenwei.me/seqkit/usage/)
- [Release v2.15.0](https://github.com/shenwei356/seqkit/releases/tag/v2.15.0)
- Shen, Sipos and Zhao (2024), SeqKit2. DOI: `10.1002/imt2.191`.
- Shen et al. (2016), SeqKit. DOI: `10.1371/journal.pone.0163962`; PMID: `27706213`.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
