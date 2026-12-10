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
| SNP   | A        | 99.662% | 99.839%   | 99.750%     | 12,357 | 5,906  |
| SNP   | B        | 99.804% | 99.919%   | **99.861%** | 7,164  | 2,967  |
| SNP   | C        | 99.537% | 99.695%   | 99.616%     | 16,922 | 11,136 |
| INDEL | A        | 98.249% | 98.421%   | 98.335%     | 15,150 | 14,428 |
| INDEL | B        | 98.451% | 98.519%   | **98.485%** | 13,401 | 13,565 |
| INDEL | C        | 94.910% | 96.197%   | 95.549%     | 44,056 | 34,371 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN     | FP     |
| ----- | -------- | ------- | --------- | ----------- | ------ | ------ |
| SNP   | A        | 99.763% | 99.883%   | 99.823%     | 8,651  | 4,296  |
| SNP   | B        | 99.883% | 99.963%   | **99.923%** | 4,267  | 1,359  |
| SNP   | C        | 99.666% | 99.769%   | 99.717%     | 12,206 | 8,450  |
| INDEL | A        | 99.032% | 99.097%   | 99.064%     | 8,381  | 8,267  |
| INDEL | B        | 99.196% | 99.188%   | **99.192%** | 6,960  | 7,451  |
| INDEL | C        | 97.251% | 97.915%   | 97.582%     | 23,797 | 19,027 |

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
| SNP   | A        | 99.844% | 99.930%   | **99.887%** | 5,253 | 2,342 |
| SNP   | B        | 99.851% | 99.889%   | 99.870%     | 5,008 | 3,755 |
| SNP   | C        | 99.840% | 99.894%   | 99.867%     | 5,390 | 3,567 |
| INDEL | A        | 99.626% | 99.649%   | **99.637%** | 1,966 | 1,913 |
| INDEL | B        | 99.640% | 99.634%   | 99.637%     | 1,890 | 1,994 |
| INDEL | C        | 98.645% | 98.818%   | 98.731%     | 7,119 | 6,433 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.914% | 99.931%   | 99.923%     | 2,882 | 2,320 |
| SNP   | B        | 99.921% | 99.900%   | 99.910%     | 2,673 | 3,358 |
| SNP   | C        | 99.926% | 99.925%   | **99.925%** | 2,507 | 2,542 |
| INDEL | A        | 99.867% | 99.828%   | **99.848%** | 698   | 938   |
| INDEL | B        | 99.876% | 99.818%   | 99.847%     | 653   | 995   |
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
| A        | 98.84% | 99.93%    | 99.38%     | 287 | 17 |
| B        | 99.34% | 99.84%    | **99.59%** | 178 | 43 |

**90 Gb**

| Workflow | Recall | Precision | F1         | FN  | FP |
| -------- | ------ | --------- | ---------- | --- | -- |
| A        | 99.11% | 99.92%    | 99.51%     | 222 | 19 |
| B        | 99.48% | 99.94%    | **99.71%** | 142 | 15 |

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
| A        | **99.865%** (10,576) | 99.524% (43,897)     | 99.211% (75,149)     | 90.488% (10,761,796)    |
| B        | 99.852% (11,623)     | **99.642%** (33,013) | **99.469%** (50,467) | **93.788%** (7,354,378) |
| C        | 99.753% (19,417)     | 98.993% (92,571)     | 97.958% (193,474)    | 55.598% (37,621,000)    |

**90 Gb**

| Workflow | Small, GIAB v4.2.1  | Small, T2T-Q100      | Full, GT             | Full, BASEPAIR          |
| -------- | ------------------- | -------------------- | -------------------- | ----------------------- |
| A        | **99.919%** (6,348) | 99.700% (27,640)     | 99.444% (52,990)     | 91.286% (9,884,374)     |
| B        | 99.909% (7,153)     | **99.805%** (17,979) | **99.670%** (31,350) | **94.914%** (6,096,270) |
| C        | 99.892% (8,470)     | 99.390% (56,175)     | 98.348% (156,748)    | 56.280% (37,216,100)    |

## HG003

HG003 is the father of HG002: PacBio Revio, SPRQ chemistry, public data. It is in no training set of pbcall, but half
of its genome is shared with HG002.

- 60 and 90 Gb of HiFi reads, the same commands as for HG002 ([Reproduce](reproduce.md)).
- pbdv on the RTX PRO 6000 ([Method](method.md)).
- The truth is GIAB v4.2.1 (the noinconsistent BED, chr1–22). T2T-Q100 has no truth for HG003, and GIAB has no SV truth
  for it.

### Small variants, GIAB v4.2.1

pbhappy as above. As for HG002, A is ahead of B on GIAB v4.2.1. HG003 has no T2T-Q100 truth, so it cannot check the calls where A and B differ.

**60 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.710% | 99.873%   | **99.792%** | 9,650 | 4,216 |
| SNP   | B        | 99.718% | 99.836%   | 99.777%     | 9,390 | 5,467 |
| SNP   | C        | 99.716% | 99.828%   | 99.772%     | 9,464 | 5,736 |
| INDEL | A        | 99.396% | 99.487%   | **99.442%** | 3,048 | 2,679 |
| INDEL | B        | 99.393% | 99.467%   | 99.430%     | 3,062 | 2,788 |
| INDEL | C        | 98.219% | 98.445%   | 98.332%     | 8,985 | 8,112 |

**90 Gb**

| Type  | Workflow | Recall  | Precision | F1          | FN    | FP    |
| ----- | -------- | ------- | --------- | ----------- | ----- | ----- |
| SNP   | A        | 99.809% | 99.876%   | **99.842%** | 6,345 | 4,145 |
| SNP   | B        | 99.817% | 99.842%   | 99.830%     | 6,091 | 5,255 |
| SNP   | C        | 99.820% | 99.858%   | 99.839%     | 5,996 | 4,723 |
| INDEL | A        | 99.622% | 99.646%   | **99.634%** | 1,909 | 1,851 |
| INDEL | B        | 99.628% | 99.634%   | 99.631%     | 1,877 | 1,913 |
| INDEL | C        | 99.247% | 99.246%   | 99.246%     | 3,801 | 3,950 |

### aardvark

`compare --preset small` against GIAB v4.2.1, GT, as above.

| Workflow | 60 Gb                | 90 Gb                |
| -------- | -------------------- | -------------------- |
| A        | **99.764%** (18,258) | **99.826%** (13,435) |
| B        | 99.750% (19,283)     | 99.816% (14,239)     |
| C        | 99.628% (28,709)     | 99.781% (16,927)     |

[Back to the overview](../README.md)
