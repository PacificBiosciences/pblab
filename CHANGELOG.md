# Changelog

The important changes of each pblab release, newest first. The commits of each build: [Method](docs/method.md#versions).

## 20261204 (2026-12-04)

- pbalign aligns HiFi reads about 10% faster, contigs 20–50% faster and lifts about 15% faster, with the same accuracy.
  Contigs and the lift need less memory.
- pbalign writes the optional tags `MD` (`--MD`), `cs` (`--cs`) and `de` (`--de`), as minimap2 does.
- pbalign `--preset TRANSCRIPT` has new options for spliced reads: `--junc-bed`, `--two-pass`, `--spsc` and
  `--splice-strand`.
- `pbalign index` no longer hangs when the process may start only a few threads.

## 20261201b (2026-12-01)

- pbhifiasm uses less memory by default, at the same speed and with the same contigs. The new option `--memory-preset`
  gives two low-memory modes: `LOW_MEMORY` needs about half the memory at about 2x the time; `ULTRA_LOW_MEMORY` needs
  less again.
- pbhappy reads IUPAC codes in the reference as N, as RTG Tools does. The NCBI GRCh38 FASTA now works as it is, with the
  same scores as the GIAB reference.
- Replaces release 20261201.

## 20261130b (2026-11-30)

- pbalign breaks ties between equal alignments with a per-read hash (new option `--seed`, as in minimap2). Reads in
  identical copies now spread over the copies. The speed is the same; the accuracy changes only in the last digit.

## 20261130 (2026-11-30)

- pbhifiasm assembles about 1.5x faster, with the same contigs.
- pbdv needs less memory: pbdv somatic now runs on a 32 GiB GPU instance. The calls are the same.
- pbhappy scores now match hap.py v0.3.15 with RTG Tools 3.13.
- pbsamoa writes CRAM 3.1 by default (smaller files).
- pbtruvari can limit the time of each mafft region (new option).
- pbcall preview metrics: fewer indel errors, at about 1.5x the run time.

## 20261126b (2026-11-26)

- New tool: pbhifiasm, the HiFi assembler (CPU only, one command).
- The aligner pbweave is now pbalign.
- pbcall: preview metrics only.
- Replaces release 20261126.

## 20261021 (2026-10-21)

- First release: pbweave (the aligner), pbdv, pbhappy, pbtruvari and pbsamoa.
