# Changelog

The important changes of each pblab release, newest first. The commits of each build: [Method](docs/method.md#versions).

## 20261231 (2026-12-31)

- The same programs as 20261230. `THIRD-PARTY/` now also has the license texts of small libraries that were missing in its
  list.

## 20261230 (2026-12-31)

- pbalign is faster for HiFi reads, contigs and the lift. The GRCh38 index is 45% smaller; make it again with
  `pbalign index` to get this. New options: `--chunk`, `--split-by-sample`, `--input-reference` and `--log-interval`.
- pbalign `--preset TRANSCRIPT` finds more junctions near the ends of a read without an annotation, and needs much less
  memory. Correction: the transcript time on the pages of 20261210 (1:43 min) came from an earlier build. That release
  takes 3:31 min for the 52.3 M reads, this one 2:16 min. The comparison with other aligners is removed.
- pbhifiasm has trio binning (`--pat-yak`, `--mat-yak`). It keeps all repeated k-mers when the k-mer histogram has no peak,
  as hifiasm does.
- pbdv reads several BAM or CRAM files of one sample from a FOFN.
- All numbers are measured again. HG002 is now scored against GIAB v5.0q only, because NIST lists v4.2.1 as deprecated for
  HG002.
- License: the Pacific Biosciences Software License Agreement (`LICENSE.md`). The archive also has the license texts of
  the included code (`THIRD-PARTY/`).

## 20261210 (2026-12-10)

- pbalign `--preset TRANSCRIPT` spliced RNA alignment overhaul (microexon rescue, terminal and duplicated exon recovery,
  parallel BED loader, splice DP cache): time corrected in 20261230.
- pbalign HiFi read alignment and GRCh38 indexing are faster (60 Gb unsorted 18 s, 90 Gb unsorted 27 s, HIFI index 2.2 s),
  adds `--haplotag` in one-step `align --assembly-index`, and speeds up `--preset SUBREAD`.
- pbhappy fixes haploid query genotypes, makes `-f` optional, and skips VCF records with ploidy > 2 with a warning.
- pbhifiasm (`3e6762c`) fixes graph, index, SIMD, and I/O edge cases (identical contigs).
- pbsamoa (`d95c9dc`) fixes a BGZF reader teardown deadlock and reduces encoder queue memory/backpressure.
- pbcall preview metrics (`1.19.0`, `076f971`): ~30% faster and ~40% less memory (60 Gb 1:23 min / 30 GiB, 90 Gb 1:34 min / 37 GiB) with higher SNP, indel, and SV accuracy on HG002 and HG003.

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
