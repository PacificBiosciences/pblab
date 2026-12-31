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

## Small variants, GIAB v5.0q

PASS calls, scored with pbhappy: the vcfeval engine, `--star-as-ref --gender male` and the 127 GIAB v2.0 stratifications.

GIAB v5.0q is the current GIAB benchmark of HG002, a draft set made from its complete T2T assembly. It includes chrX and
chrY. [NIST](https://www.nist.gov/programs-projects/genome-bottle) lists v4.2.1 as deprecated for HG002, so
these pages score HG002 against v5.0q only.

pbcall writes the chrX and chrY calls outside the PARs as haploid. hap.py expects them as homozygous for a male sample,
so the scored VCFs have them written that way ([Reproduce](reproduce.md#6-scoring)).

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN     | FP     |
| ----- | -------- | ------- | --------- | ----------- | ------ | ------ |
| SNP   | A        | 99.711% | 99.864%   | 99.788%     | 10,562 | 4,972  |
| SNP   | B        | 99.899% | 99.938%   | **99.919%** | 3,674  | 2,270  |
| SNP   | C        | 99.540% | 99.700%   | 99.620%     | 16,792 | 10,954 |
| INDEL | A        | 98.395% | 98.547%   | 98.471%     | 13,889 | 13,279 |
| INDEL | B        | 98.648% | 98.692%   | **98.670%** | 11,698 | 11,983 |
| INDEL | C        | 94.915% | 96.205%   | 95.556%     | 44,000 | 34,295 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN     | FP     |
| ----- | -------- | ------- | --------- | ----------- | ------ | ------ |
| SNP   | A        | 99.759% | 99.892%   | 99.826%     | 8,792  | 3,959  |
| SNP   | B        | 99.956% | 99.969%   | **99.962%** | 1,596  | 1,149  |
| SNP   | C        | 99.671% | 99.775%   | 99.723%     | 12,028 | 8,240  |
| INDEL | A        | 99.121% | 99.214%   | 99.167%     | 7,610  | 7,193  |
| INDEL | B        | 99.333% | 99.326%   | **99.329%** | 5,773  | 6,184  |
| INDEL | C        | 97.258% | 97.922%   | 97.589%     | 23,728 | 18,965 |

SNP F1 inside segmental duplications (GIAB stratum `segdups`):

| Workflow | 60 Gb      | 90 Gb      |
| -------- | ---------- | ---------- |
| A        | 96.08%     | 96.11%     |
| B        | **99.08%** | **99.53%** |
| C        | 95.55%     | 96.22%     |

## Structural variants

The GIAB v5.0q SV benchmark (stvar), scored with pbtruvari:

1. split the multi-allelic records;
2. `bench --passonly --pick ac --dup-to-ins`;
3. `refine`; the numbers are from `refine.variant_summary.json`.

refine counts the truth in the regions it rescored, so the truth total differs a little by workflow (60 Gb: A 24,754,
B 26,910). pbdv calls no SVs.

**60 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP  |
| -------- | ------ | --------- | ---------- | --- | --- |
| A        | 98.64% | 99.89%    | 99.26%     | 337 | 28  |
| B        | 99.59% | 99.85%    | **99.72%** | 111 | 41  |

**90 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP  |
| -------- | ------ | --------- | ---------- | --- | --- |
| A        | 98.92% | 99.87%    | 99.40%     | 267 | 31  |
| B        | 99.84% | 99.76%    | **99.80%** | 42  | 64  |

## aardvark

[aardvark](https://github.com/PacificBiosciences/aardvark) v1.2.0 on all PASS calls without symbolic alleles, split
into biallelic records, against GIAB v5.0q:

- **Small**: `compare --preset small` with the small-variant benchmark (smvar).
- **Full**: `compare --preset large` with the complete benchmark (stvar: small variants and SVs).

Two scores, both as F1 of all variants:

- **GT** scores each variant with its genotype; FN + FP variants in brackets.
- **BASEPAIR** scores the bases of the haplotypes; FN + FP bases in brackets.

The best F1 of each column is in bold. pbdv calls no SVs, so its full scores miss them.

**60 Gb**

| Workflow | Small, GT            | Full, GT             | Full, BASEPAIR          |
| -------- | -------------------- | -------------------- | ----------------------- |
| A        | 99.583% (38,450)     | 99.251% (71,264)     | 90.256% (10,853,470)    |
| B        | **99.721%** (25,654) | **99.607%** (37,319) | **95.818%** (4,999,440) |
| C        | 98.997% (92,248)     | 97.966% (192,660)    | 55.682% (37,472,218)    |

**90 Gb**

| Workflow | Small, GT            | Full, GT             | Full, BASEPAIR          |
| -------- | -------------------- | -------------------- | ----------------------- |
| A        | 99.725% (25,356)     | 99.414% (55,815)     | 90.559% (10,526,836)    |
| B        | **99.861%** (12,838) | **99.788%** (20,186) | **96.847%** (3,817,578) |
| C        | 99.394% (55,748)     | 98.358% (155,792)    | 56.366% (37,071,568)    |

## HG003

HG003 is the father of HG002: PacBio Revio, SPRQ chemistry, public data. It is in no training set of pbcall, but half
of its genome is shared with HG002.

- 60 and 90 Gb of HiFi reads, the same commands as for HG002 ([Reproduce](reproduce.md)).
- pbdv on the RTX PRO 6000 ([Method](method.md)).
- The truth is GIAB v4.2.1 (the noinconsistent BED, chr1–22). GIAB v5.0q exists for HG002 only, and GIAB has no SV truth
  for HG003.

### Small variants, GIAB v4.2.1

pbhappy as above. Two tables per read set: all benchmark regions, and the benchmark regions outside segmental
duplications (the GIAB v2.0 stratum `notinsegdups`).

- Over all regions, B has the most SNP false positives. Most of them are inside segmental duplications. Outside
  them, the SNP F1 of A and B differs by less than 0.01 percentage points; B still has more false positives than A
  (60 Gb: 2,228 and 1,965; 90 Gb: 2,563 and 1,823).
- GIAB v4.2.1 was built mostly from reads aligned to GRCh38
  ([Wagner et al. 2022](https://doi.org/10.1016/j.xgen.2022.100128)). B places the reads through the sample's own
  assembly.
- For HG002, the assembly-based truth v5.0q ranks B first inside segmental duplications ([above](#small-variants-giab-v50q)).
  HG003 has no such truth, so these pages cannot tell which of its extra calls are right.

**60 Gb, all regions**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.767% | 99.897%   | **99.832%** | 7,765 | 3,430 |
| SNP   | B        | 99.772% | 99.727%   | 99.750%     | 7,582 | 9,095 |
| SNP   | C        | 99.716% | 99.838%   | 99.777%     | 9,462 | 5,403 |
| INDEL | A        | 99.427% | 99.496%   | **99.462%** | 2,889 | 2,633 |
| INDEL | B        | 99.453% | 99.423%   | 99.438%     | 2,758 | 3,017 |
| INDEL | C        | 98.218% | 98.447%   | 98.332%     | 8,988 | 8,104 |

**60 Gb, outside segmental duplications**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.848% | 99.939%   | **99.893%** | 4,875 | 1,965 |
| SNP   | B        | 99.854% | 99.931%   | 99.892%     | 4,684 | 2,228 |
| SNP   | C        | 99.775% | 99.891%   | 99.833%     | 7,219 | 3,483 |
| INDEL | A        | 99.445% | 99.515%   | 99.480%     | 2,742 | 2,485 |
| INDEL | B        | 99.473% | 99.528%   | **99.501%** | 2,603 | 2,421 |
| INDEL | C        | 98.213% | 98.448%   | 98.330%     | 8,834 | 7,940 |

**90 Gb, all regions**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.796% | 99.905%   | **99.851%** | 6,790 | 3,154 |
| SNP   | B        | 99.822% | 99.745%   | 99.783%     | 5,921 | 8,518 |
| SNP   | C        | 99.820% | 99.869%   | 99.845%     | 5,991 | 4,356 |
| INDEL | A        | 99.622% | 99.645%   | **99.634%** | 1,905 | 1,856 |
| INDEL | B        | 99.633% | 99.580%   | 99.606%     | 1,851 | 2,201 |
| INDEL | C        | 99.246% | 99.247%   | 99.246%     | 3,804 | 3,943 |

**90 Gb, outside segmental duplications**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.885% | 99.943%   | **99.914%** | 3,691 | 1,823 |
| SNP   | B        | 99.897% | 99.920%   | 99.909%     | 3,288 | 2,563 |
| SNP   | C        | 99.878% | 99.909%   | 99.894%     | 3,896 | 2,907 |
| INDEL | A        | 99.644% | 99.667%   | 99.655%     | 1,760 | 1,710 |
| INDEL | B        | 99.653% | 99.674%   | **99.663%** | 1,715 | 1,673 |
| INDEL | C        | 99.258% | 99.254%   | 99.256%     | 3,666 | 3,831 |

### aardvark

`compare --preset small` against GIAB v4.2.1, all regions, GT, as above.

| Workflow | 60 Gb                | 90 Gb                |
| -------- | -------------------- | -------------------- |
| A        | **99.801%** (15,354) | **99.832%** (12,973) |
| B        | 99.737% (20,333)     | 99.781% (16,908)     |
| C        | 99.633% (28,366)     | 99.786% (16,552)     |

[Back to the overview](../README.md)
