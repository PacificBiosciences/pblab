# Accuracy

HG002: PacBio Revio, SPRQ-Nx chemistry, public data, 60 and 90 Gb of HiFi reads, GRCh38. A second genome:
[HG003](#hg003).

Three workflows:

- **A**: pbalign → pbcall
- **B**: pbhifiasm → contigs → lift → pbcall
- **C**: pbalign → pbdv

> **pbcall: preview metrics.** pbcall is not part of the release. Workflows A and B show what it does today; workflow C
> uses released tools only.
>
> pbcall's models were trained with this HG002 read set, on every chromosome but chr20. Its HG002 numbers are therefore
> in-sample. HG003 is in no training set, but it is HG002's father.

How the calls were made:

- pbcall ran with `--haploid-xy` and its panel. In B it reads the lifted reads and the contigs (`--asm-bam`)
  ([pbcall](pbcall.md)).
- C is the pbdv VCF of the Fastest run (RTX PRO 6000).

The best F1 of each row group is in bold. VCFs, truths and commands: [Reproduce](reproduce.md).

## Small variants

PASS calls, scored with pbhappy: the vcfeval engine and the 127 GIAB v2.0 stratifications.

pbcall writes the chrX and chrY calls outside the PARs as haploid. hap.py expects them as homozygous for a male sample,
so the scored VCFs have them written that way ([Reproduce](reproduce.md#6-scoring)).

### T2T-Q100 v1.1

The small-variant benchmark (smvar), the more complete truth. pbhappy runs with `--star-as-ref --gender male`.

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN     | FP     |
| ----- | -------- | ------- | --------- | ----------- | ------ | ------ |
| SNP   | A        | 99.639% | 99.837%   | 99.738%     | 13,196 | 5,984  |
| SNP   | B        | 99.805% | 99.911%   | **99.858%** | 7,141  | 3,252  |
| SNP   | C        | 99.537% | 99.695%   | 99.616%     | 16,920 | 11,135 |
| INDEL | A        | 98.172% | 98.351%   | 98.261%     | 15,822 | 15,063 |
| INDEL | B        | 98.367% | 98.454%   | **98.411%** | 14,131 | 14,152 |
| INDEL | C        | 94.910% | 96.198%   | 95.550%     | 44,053 | 34,369 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN     | FP     |
| ----- | -------- | ------- | --------- | ----------- | ------ | ------ |
| SNP   | A        | 99.741% | 99.891%   | 99.816%     | 9,478  | 3,994  |
| SNP   | B        | 99.883% | 99.960%   | **99.921%** | 4,270  | 1,468  |
| SNP   | C        | 99.666% | 99.769%   | 99.717%     | 12,206 | 8,449  |
| INDEL | A        | 98.965% | 99.048%   | 99.006%     | 8,958  | 8,717  |
| INDEL | B        | 99.139% | 99.121%   | **99.130%** | 7,450  | 8,063  |
| INDEL | C        | 97.251% | 97.915%   | 97.582%     | 23,795 | 19,027 |

### GIAB v4.2.1

The noinconsistent BED, chr1–22.

Against GIAB v4.2.1, A is slightly ahead of B for SNPs. For indels they are even.

The two truths disagree where A and B differ. Take the PASS SNPs inside both benchmark regions
([Reproduce](reproduce.md#6-scoring)):

- Of the SNPs only B calls, T2T-Q100 confirms 97% (60 Gb) and 98% (90 Gb).
- Of the SNPs only A calls, it confirms 20% and 11%.

GIAB v4.2.1 was built mostly from reads aligned to GRCh38
([Wagner et al. 2022](https://doi.org/10.1016/j.xgen.2022.100128)). B places the reads through the sample's own
assembly.

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.830% | 99.937%   | **99.883%** | 5,709 | 2,134 |
| SNP   | B        | 99.838% | 99.891%   | 99.864%     | 5,438 | 3,688 |
| SNP   | C        | 99.840% | 99.894%   | 99.867%     | 5,391 | 3,567 |
| INDEL | A        | 99.617% | 99.652%   | 99.635%     | 2,012 | 1,895 |
| INDEL | B        | 99.640% | 99.632%   | **99.636%** | 1,891 | 2,007 |
| INDEL | C        | 98.645% | 98.818%   | 98.731%     | 7,118 | 6,433 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.899% | 99.945%   | 99.922%     | 3,397 | 1,840 |
| SNP   | B        | 99.904% | 99.904%   | 99.904%     | 3,224 | 3,241 |
| SNP   | C        | 99.926% | 99.925%   | **99.925%** | 2,507 | 2,542 |
| INDEL | A        | 99.860% | 99.839%   | **99.850%** | 734   | 875   |
| INDEL | B        | 99.878% | 99.819%   | 99.848%     | 643   | 988   |
| INDEL | C        | 99.587% | 99.565%   | 99.576%     | 2,169 | 2,373 |

## Structural variants

The T2T-Q100 v1.1 SV benchmark (stvar, draft V0.019), scored with pbtruvari:

1. split the multi-allelic records;
2. `bench --passonly --pick ac --dup-to-ins`;
3. `refine`; the numbers are from `refine.variant_summary.json`.

refine counts the truth in the regions it rescored, so the truth total differs a little by workflow (60 Gb: A 24,740,
B 26,764). pbdv calls no SVs.

**60 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP |
| -------- | ------ | --------- | ---------- | --- | -- |
| A        | 98.54% | 99.90%    | 99.21%     | 362 | 25 |
| B        | 99.30% | 99.88%    | **99.59%** | 188 | 33 |

**90 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP |
| -------- | ------ | --------- | ---------- | --- | -- |
| A        | 98.87% | 99.94%    | 99.40%     | 281 | 14 |
| B        | 99.48% | 99.95%    | **99.71%** | 141 | 14 |

## aardvark

[aardvark](https://github.com/PacificBiosciences/aardvark) v1.2.0 on all PASS calls without symbolic alleles, split
into biallelic records:

- **Small**: `compare --preset small` against GIAB v4.2.1 and against T2T-Q100 v1.1 smvar.
- **Full**: `compare --preset large` against the complete T2T-Q100 v1.1 (small variants and SVs).

Two scores, both as F1 of all variants:

- **GT** scores each variant with its genotype; FN + FP variants in brackets. The "Small" columns are GT.
- **BASEPAIR** scores the bases of the haplotypes; FN + FP bases in brackets.

The best F1 of each column is in bold. pbdv calls no SVs, so its full scores miss them.

**60 Gb**

| Workflow | Small, GIAB v4.2.1   | Small, T2T-Q100      | Full, GT             | Full, BASEPAIR          |
| -------- | -------------------- | -------------------- | -------------------- | ----------------------- |
| A        | **99.862%** (10,818) | 99.501% (45,940)     | 99.196% (76,513)     | 90.302% (10,939,666)    |
| B        | 99.847% (11,978)     | **99.627%** (34,357) | **99.460%** (51,312) | **94.031%** (7,059,886) |
| C        | 99.753% (19,417)     | 98.993% (92,565)     | 97.958% (193,469)    | 55.597% (37,621,154)    |

**90 Gb**

| Workflow | Small, GIAB v4.2.1  | Small, T2T-Q100      | Full, GT             | Full, BASEPAIR          |
| -------- | ------------------- | -------------------- | -------------------- | ----------------------- |
| A        | **99.918%** (6,419) | 99.684% (29,153)     | 99.446% (52,803)     | 91.214% (9,935,872)     |
| B        | 99.904% (7,548)     | **99.793%** (19,082) | **99.673%** (31,110) | **95.061%** (5,913,590) |
| C        | 99.892% (8,470)     | 99.390% (56,171)     | 98.348% (156,745)    | 56.280% (37,216,262)    |

## HG003

HG003 is the father of HG002: PacBio Revio, SPRQ chemistry, public data. It is in no training set of pbcall, but half
of its genome is shared with HG002.

- 60 and 90 Gb of HiFi reads, the same commands as for HG002 ([Reproduce](reproduce.md)).
- pbalign 901aa3c; pbdv on the RTX PRO 6000 ([Method](method.md)).
- The truth is GIAB v4.2.1 (the noinconsistent BED, chr1–22). T2T-Q100 has no truth for HG003, and GIAB has no SV truth
  for it.

### Small variants, GIAB v4.2.1

pbhappy as above. As for HG002, A is ahead of B for SNPs. For indels B is slightly ahead: by 0.004 at 60 Gb and 0.007
at 90 Gb. HG003 has no T2T-Q100 truth, so it cannot check the calls where A and B differ.

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.701% | 99.877%   | **99.789%** | 9,958 | 4,103 |
| SNP   | B        | 99.715% | 99.838%   | 99.776%     | 9,470 | 5,407 |
| SNP   | C        | 99.716% | 99.828%   | 99.772%     | 9,464 | 5,736 |
| INDEL | A        | 99.377% | 99.480%   | 99.429%     | 3,143 | 2,715 |
| INDEL | B        | 99.396% | 99.470%   | **99.433%** | 3,047 | 2,772 |
| INDEL | C        | 98.219% | 98.445%   | 98.332%     | 8,985 | 8,112 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.792% | 99.881%   | 99.837%     | 6,929 | 3,946 |
| SNP   | B        | 99.814% | 99.839%   | 99.827%     | 6,184 | 5,347 |
| SNP   | C        | 99.820% | 99.858%   | **99.839%** | 5,996 | 4,723 |
| INDEL | A        | 99.608% | 99.639%   | 99.623%     | 1,979 | 1,887 |
| INDEL | B        | 99.630% | 99.631%   | **99.630%** | 1,866 | 1,932 |
| INDEL | C        | 99.247% | 99.246%   | 99.246%     | 3,801 | 3,950 |

### aardvark

`compare --preset small` against GIAB v4.2.1, GT, as above.

| Workflow | 60 Gb                | 90 Gb                |
| -------- | -------------------- | -------------------- |
| A        | **99.759%** (18,607) | **99.820%** (13,926) |
| B        | 99.751% (19,247)     | 99.813% (14,426)     |
| C        | 99.628% (28,709)     | 99.781% (16,927)     |

[Back to the overview](../README.md)
