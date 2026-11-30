# Changelog

What changed between the pblab releases and the bundles they are built from, newest first. All tools report version
26.3.99; the commit identifies the build ([Method](docs/method.md#versions)).

## Next release (bundle 20261130)

Not released yet. The pbhifiasm numbers of these pages are from this build.

| Tool      | 20261126b | Next    |
| --------- | --------- | ------- |
| pbalign   | beab3d9   | beab3d9 |
| pbhifiasm | a0fc035   | 0de7573 |
| pbdv      | eb4c1ca   | 524b26f |
| pbhappy   | 92cce05   | 2c37a41 |
| pbtruvari | 1a4cf4b   | d7ea9d0 |
| pbsamoa   | e0b0f08   | ac74906 |

- **pbhifiasm:** faster, with the same contigs. Fastest: 60 Gb 2:12 → 1:26 min, 90 Gb 4:18 → 2:42 min. Cheapest
  (m7a.16xlarge): 60 Gb 6:14 → 3:56 min, 90 Gb 12:24 → 7:54 min. One binary takes the AVX-512 or the AVX2 code paths
  at run time. New option `-r,--rounds` (rounds of read correction, as hifiasm `-r`; the default 3 gives the output of
  hifiasm). Peak memory with 256 threads is higher: 60 Gb 85 → 102 GiB, 90 Gb 125 → 141 GiB.
- **pbdv:** less memory on hosts with less than 48 GiB: `pbdv somatic` runs on a 32 GiB L4 instance (g6.2xlarge)
  without swap. The same calls: the VCF and gVCF of 60 and 90 Gb are identical to those of 20261126b.
- **pbhappy:** `--engine vcfeval` now follows hap.py v0.3.15 with RTG Tools 3.13. `--engine xcmp` now follows hap.py
  for haploid truth genotypes and filtered query calls. Scores can change slightly; the pages still show the scores of
  20261126b.
- **pbtruvari:** new option `refine --mafft-timeout` (a time limit per mafft region). The default 0 keeps the output
  of truvari.
- **pbsamoa:** CRAM output is CRAM 3.1 by default (qualities in rANS 4x16; `QS=rans4x8` writes CRAM 3.0), with
  5 M bases per slice (before: 20 M).
- **pbalign:** no change.

## 20261126b (2026-11-26)

Replaces release 20261126 (a release tag cannot be used again).

- New tool **pbhifiasm**: the HiFi assembler, CPU only, one command (`pbhifiasm [options] reads`).
- The aligner is **pbalign** (before: pbweave).
- pbalign beab3d9, pbhifiasm a0fc035, pbdv eb4c1ca, pbhappy 92cce05, pbtruvari 1a4cf4b, pbsamoa e0b0f08.
- Research Use Only; the archive has no license file.
- pbcall is experimental and not part of the release.

## 20261021 (2026-10-21)

First release: pbweave (the aligner), pbdv, pbhappy, pbtruvari and pbsamoa; license BSD-3-Clause-Clear.
