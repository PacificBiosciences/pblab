# Changelog

The important changes of each pblab release, newest first. The commits of each build: [Method](docs/method.md#versions).

## Next release (bundle 20261130)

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
