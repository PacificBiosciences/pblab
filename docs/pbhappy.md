# pbhappy

Small-variant benchmarking against GIAB, with stratifications. A reimplementation of hap.py and its RTG Tools vcfeval
engine in C++, written after reading their source.

All numbers: HG002 (PacBio Revio, SPRQ-Nx chemistry, public data), 60 and 90 Gb of HiFi reads, GRCh38.

| Reads | Comparison                                           | Setup                            | Time     | Peak memory |
| ----- | ---------------------------------------------------- | -------------------------------- | -------- | ----------- |
| 60 Gb | pbcall VCF vs GIAB v5.0q, 127 strata, vcfeval engine | 128 cores + SMT, `--threads 256` | **12 s** | 26 GiB      |
| 90 Gb | pbcall VCF vs GIAB v5.0q, 127 strata, vcfeval engine | 128 cores + SMT, `--threads 256` | **11 s** | 26 GiB      |

- pbhappy scored the small variants of these pages: [Accuracy](accuracy.md).
- `q.vcf.gz` is the pbcall VCF, with its haploid chrX and chrY calls written as homozygous
  ([Reproduce](reproduce.md#6-scoring)).

```bash
pbhappy HG002_GRCh38_v5.0q_smvar.vcf.gz q.vcf.gz --pass-only -r human_GRCh38_no_alt_analysis_set.fasta \
    -f HG002_GRCh38_v5.0q_smvar.benchmark.bed --stratification v2.0-GRCh38-stratifications.tsv \
    --engine=vcfeval --star-as-ref --gender male --threads 256 -o v50q
```

Download: release [20261231](../README.md#downloads).

[Back to the overview](../README.md)
