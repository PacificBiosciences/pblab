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
| SNP   | A        | 99.642% | 99.837%   | 99.739%     | 13,064 | 5,982  |
| SNP   | B        | 99.806% | 99.912%   | **99.859%** | 7,097  | 3,226  |
| SNP   | C        | 99.537% | 99.694%   | 99.615%     | 16,926 | 11,182 |
| INDEL | A        | 98.174% | 98.352%   | 98.262%     | 15,806 | 15,062 |
| INDEL | B        | 98.367% | 98.455%   | **98.411%** | 14,132 | 14,149 |
| INDEL | C        | 94.910% | 96.198%   | 95.550%     | 44,056 | 34,366 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN     | FP     |
| ----- | -------- | ------- | --------- | ----------- | ------ | ------ |
| SNP   | A        | 99.740% | 99.891%   | 99.816%     | 9,490  | 3,992  |
| SNP   | B        | 99.883% | 99.960%   | **99.922%** | 4,260  | 1,468  |
| SNP   | C        | 99.666% | 99.768%   | 99.717%     | 12,194 | 8,485  |
| INDEL | A        | 98.965% | 99.048%   | 99.006%     | 8,958  | 8,716  |
| INDEL | B        | 99.140% | 99.122%   | **99.131%** | 7,441  | 8,055  |
| INDEL | C        | 97.251% | 97.915%   | 97.582%     | 23,796 | 19,030 |

### GIAB v4.2.1

The noinconsistent BED, chr1–22.

Against GIAB v4.2.1, A is slightly ahead of B for SNPs. For indels they are even.

The two truths disagree where A and B differ. Take the PASS SNPs inside both benchmark regions
([Reproduce](reproduce.md#6-scoring)):

- Of the SNPs only B calls, T2T-Q100 confirms 97% (60 Gb) and 98% (90 Gb).
- Of the SNPs only A calls, it confirms 20% and 10%.

GIAB v4.2.1 was built mostly from reads aligned to GRCh38
([Wagner et al. 2022](https://doi.org/10.1016/j.xgen.2022.100128)). B places the reads through the sample's own
assembly.

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.830% | 99.937%   | **99.883%** | 5,722 | 2,131 |
| SNP   | B        | 99.838% | 99.891%   | 99.865%     | 5,441 | 3,679 |
| SNP   | C        | 99.840% | 99.894%   | 99.867%     | 5,391 | 3,572 |
| INDEL | A        | 99.617% | 99.648%   | 99.633%     | 2,013 | 1,915 |
| INDEL | B        | 99.640% | 99.632%   | **99.636%** | 1,893 | 2,008 |
| INDEL | C        | 98.645% | 98.818%   | 98.731%     | 7,119 | 6,432 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.899% | 99.945%   | 99.922%     | 3,407 | 1,850 |
| SNP   | B        | 99.904% | 99.904%   | 99.904%     | 3,229 | 3,249 |
| SNP   | C        | 99.926% | 99.925%   | **99.925%** | 2,496 | 2,541 |
| INDEL | A        | 99.861% | 99.839%   | **99.850%** | 733   | 877   |
| INDEL | B        | 99.878% | 99.819%   | 99.849%     | 640   | 987   |
| INDEL | C        | 99.587% | 99.566%   | 99.576%     | 2,168 | 2,371 |

## Structural variants

The T2T-Q100 v1.1 SV benchmark (stvar, draft V0.019), scored with pbtruvari:

1. split the multi-allelic records;
2. `bench --passonly --pick ac --dup-to-ins`;
3. `refine`; the numbers are from `refine.variant_summary.json`.

refine counts the truth in the regions it rescored, so the truth total differs a little by workflow (60 Gb: A 24,748,
B 26,759). pbdv calls no SVs.

**60 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP |
| -------- | ------ | --------- | ---------- | --- | -- |
| A        | 98.54% | 99.90%    | 99.21%     | 362 | 25 |
| B        | 99.30% | 99.88%    | **99.59%** | 186 | 33 |

**90 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP |
| -------- | ------ | --------- | ---------- | --- | -- |
| A        | 98.86% | 99.94%    | 99.40%     | 282 | 14 |
| B        | 99.48% | 99.96%    | **99.72%** | 141 | 12 |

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
| A        | **99.862%** (10,851) | 99.503% (45,787)     | 99.197% (76,419)     | 90.244% (11,006,672)    |
| B        | 99.847% (11,980)     | **99.627%** (34,306) | **99.461%** (51,231) | **94.039%** (7,049,328) |
| C        | 99.753% (19,421)     | 98.993% (92,621)     | 97.957% (193,553)    | 55.590% (37,625,160)    |

**90 Gb**

| Workflow | Small, GIAB v4.2.1  | Small, T2T-Q100      | Full, GT             | Full, BASEPAIR          |
| -------- | ------------------- | -------------------- | -------------------- | ----------------------- |
| A        | **99.918%** (6,438) | 99.684% (29,163)     | 99.446% (52,820)     | 91.191% (9,960,298)     |
| B        | 99.904% (7,555)     | **99.793%** (19,049) | **99.673%** (31,064) | **95.061%** (5,913,270) |
| C        | 99.892% (8,458)     | 99.390% (56,191)     | 98.349% (156,725)    | 56.272% (37,220,282)    |

## HG003

HG003 is the father of HG002: PacBio Revio, SPRQ chemistry, public data. It is in no training set of pbcall, but half
of its genome is shared with HG002.

- 60 and 90 Gb of HiFi reads, the same commands as for HG002 ([Reproduce](reproduce.md)).
- pbalign beab3d9; pbdv on the RTX PRO 6000 ([Method](method.md)).
- The truth is GIAB v4.2.1 (the noinconsistent BED, chr1–22). T2T-Q100 has no truth for HG003, and GIAB has no SV truth
  for it.

### Small variants, GIAB v4.2.1

pbhappy as above. As for HG002, A is ahead of B for SNPs. For indels B is slightly ahead: by 0.003 at 60 Gb and 0.008
at 90 Gb. HG003 has no T2T-Q100 truth, so it cannot check the calls where A and B differ.

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.701% | 99.877%   | **99.789%** | 9,961 | 4,098 |
| SNP   | B        | 99.716% | 99.836%   | 99.776%     | 9,461 | 5,466 |
| SNP   | C        | 99.715% | 99.827%   | 99.771%     | 9,467 | 5,750 |
| INDEL | A        | 99.377% | 99.480%   | 99.429%     | 3,143 | 2,715 |
| INDEL | B        | 99.396% | 99.468%   | **99.432%** | 3,046 | 2,779 |
| INDEL | C        | 98.219% | 98.445%   | 98.332%     | 8,985 | 8,112 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.791% | 99.882%   | 99.836%     | 6,940 | 3,945 |
| SNP   | B        | 99.814% | 99.840%   | 99.827%     | 6,200 | 5,346 |
| SNP   | C        | 99.820% | 99.858%   | **99.839%** | 5,981 | 4,727 |
| INDEL | A        | 99.608% | 99.639%   | 99.623%     | 1,980 | 1,887 |
| INDEL | B        | 99.630% | 99.631%   | **99.631%** | 1,867 | 1,930 |
| INDEL | C        | 99.247% | 99.245%   | 99.246%     | 3,800 | 3,951 |

### aardvark

`compare --preset small` against GIAB v4.2.1, GT, as above.

| Workflow | 60 Gb                | 90 Gb                |
| -------- | -------------------- | -------------------- |
| A        | **99.759%** (18,605) | **99.820%** (13,936) |
| B        | 99.750% (19,308)     | 99.813% (14,444)     |
| C        | 99.628% (28,721)     | 99.781% (16,919)     |

[Back to the overview](../README.md)
