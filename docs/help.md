taf-seqkit 2.15.0-r1
Inspect FASTA, FASTQ and BAM files or convert and select records with SeqKit.

Start in a writable directory containing reads.fa and reads.fq.gz.
  taf-seqkit seqkit stats reads.fa reads.fq.gz
  Read the table on stdout. Each input has a row with counts and lengths.
  taf-seqkit seqkit fq2fa reads.fq.gz -o converted.fa
  taf-seqkit seqkit seq -m 100 -M 10000 contigs.fa -o filtered.fa
  taf-seqkit seqkit grep -f ids.txt sequences.fa -o selected.fa
  taf-seqkit seqkit locate -p ACGT genome.fa -o motifs.tsv
  Put one ID per line in ids.txt. Use fresh output names for each example.

Help and versions
  taf-seqkit --help                 This usage guide.
  taf-seqkit --version              TAFFISH package version.
  taf-seqkit --compile              Generated runner.
  taf-seqkit -- --help              Upstream help.
  taf-seqkit seqkit version         Upstream version.
  taf-seqkit seqkit replace --help  Subcommand options.
  Include seqkit before a subcommand. Otherwise the launcher may try to run
  the subcommand itself as a separate executable.

Choose a backend
  TAFFISH_CONTAINER_BACKEND=docker taf-seqkit seqkit stats reads.fa
  TAFFISH_CONTAINER_BACKEND=podman taf-seqkit seqkit stats reads.fa
  TAFFISH_CONTAINER_BACKEND=apptainer taf-seqkit seqkit stats reads.fa
  Apptainer requires Linux. On macOS use Docker or Podman.

Files and pipes
  The working directory is mounted into the container. Use one stdin source.
  Never use the file feeding stdin as output. In Docker and Podman, if you
  redirect a host file to stdin for seqkit seq and -o names that same file,
  the default check can miss the match. SeqKit may overwrite or empty the
  original input and exit 0. Keep a backup, write to a new, physically
  separate file and verify both files.
  taf-seqkit seqkit seq -r -p - < reads.fa > reverse-complement.fa
  taf-seqkit seqkit seq reads.fa -o compressed.fa.gz
  .gz, .bgz and .bgzf outputs default to BGZF. Add --out-gzip for ordinary
  .gz output. Standard output remains uncompressed.
  For spaces, quote the path for the generated shell as well.
  taf-seqkit seqkit stats '"input sequences.fa"'

Pairing and indexes
  taf-seqkit seqkit mergepe -1 R1.fq -2 R2.fq -s -o interleaved.fq
  Use matching formats and IDs in the same order. Each first mate precedes
  its second mate. A late mismatch can leave earlier pairs in the output.
  Check the exit status and rerun corrected inputs in a new file.
  taf-seqkit seqkit faidx genome.fa chr1:1000-2000 -o region.fa
  faidx needs plain or BGZF files. FASTA defaults to .fai and FASTQ to
  .fai.bin. Text indexes keep the first duplicate ID, compact indexes all.
  -f uses .seqkit.fai. BGZF text indexes also need .gzi. Missing IDs cause
  a nonzero exit even when the output contains other requested records.
  Indexes sit beside inputs. A stale .fai can return new data under an old
  ID and exit 0, even after a same-size edit. After editing or recompressing,
  use faidx -U with the same flags on a writable copy. Prepare matching
  indexes before mounting read-only. Indexed subseq and two-pass sort,
  shuffle or split may write .seqkit.fai and .gzi. A kept temporary file
  in container /tmp may disappear on exit. Use a separate writable mount.

Read from outside the working directory
  TAFFISH_DOCKER_RUN_ARGS='-v /data/references:/input:ro' \
    TAFFISH_CONTAINER_BACKEND=docker taf-seqkit seqkit stats /input/ref.fa
  TAFFISH_PODMAN_RUN_ARGS='-v /data/references:/input:ro' \
    TAFFISH_CONTAINER_BACKEND=podman taf-seqkit seqkit stats /input/ref.fa
  TAFFISH_APPTAINER_RUN_ARGS='--bind /data/references:/input:ro' \
    TAFFISH_CONTAINER_BACKEND=apptainer taf-seqkit seqkit stats /input/ref.fa

Monitoring and plots
  taf-seqkit seqkit bam -s alignments.bam 2> bam-stats.tsv
  taf-seqkit seqkit watch -B 20 -W 0 -O lengths.png reads.fq.gz
  Open the PNG, PDF or SVG on the host. The same plot options work with
  the three backend selections above.
  taf-seqkit seqkit scat -f -i fasta input-directory -o combined.fa
  -f finishes after existing files. Without it scat watches until stopped.
  BAM --exec-before and --exec-after run Bash in the container. Only use
  trusted commands. External aligners and Samtools are separate tools.

Protect your data
  Use new output paths. Existing -o files, plots and matching files in
  output directories may be replaced without --force. Shell output redirects
  can truncate files before SeqKit starts. With seq --skip-file-check,
  a symbolic or hard link from the output to the input can empty the
  original input and still exit 0. Keep file checks on and use copies.
  On macOS with Podman, if a container empties a shared file and the host
  immediately restores it in place, seqkit seq may still read an empty file
  and write an empty new output with exit 0 while the host file is intact.
  Restore a new input file from a verified backup and use a new output file.
  Verify the input inside the container and check the actual output.
  Check the exit code, stderr and record counts. stats --skip-err can exit
  successfully with incomplete results. Rerun failures in a fresh directory.
  rmdup -b can discard unique records. Omit -b when exact results matter.
  If rmdup outputs share stdout, it can close early with only duplicate data.
  Using --dup-num-file - and --dup-seqs-file - can leave a new -o file empty.
  rmdup may exit 255. Use separate new files. Check exit status and results.
  head and split2 now use decimal length suffixes (1K = 1000).
  Explicit seq -w wraps FASTQ sequence and quality lines. replace -s rejects
  longer FASTQ replacements. Use genautocomplete --file with a fresh path.
  No database or model download is required. Only an explicit version -u
  checks GitHub for updates over HTTPS.
Manual: https://bioinf.shenwei.me/seqkit/usage/
