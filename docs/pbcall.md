# pbcall

> **Preview metrics**: pbcall is not part of the release. This page shows what it does today. Its models were trained
> with this HG002 read set, on every chromosome but chr20 ([Accuracy](accuracy.md)).

Variant caller for PacBio HiFi: the SNVs, indels and structural variants of one sample, phased, in one VCF. In: a
sorted BAM with index. Out: a VCF.

All numbers: HG002 (PacBio Revio, SPRQ-Nx chemistry, public data), 60 and 90 Gb of HiFi reads, GRCh38.

- Input: the sorted [pbalign](pbalign.md) BAM.
- `--haploid-xy`, because HG002 is male.
- The haplotype panel of pbcall: 221 samples, without HG002 and its parents. It is built into pbcall.
- pbcall runs on the CPU.

## Fastest

One AMD EPYC 9755 CPU (128 cores + SMT), `-j 256`.

| Reads | pbcall time  | Peak memory | Records   |
| ----- | ------------ | ----------- | --------- |
| 60 Gb | **1:23 min** | 30 GiB      | 6,471,432 |
| 90 Gb | **1:34 min** | 37 GiB      | 6,628,370 |

## Cheapest

AWS EC2 m7a.16xlarge spot instance (64 cores, 256 GiB, `-j 64`), 2026-12-11. Compute cost: the pbcall run at the spot
price of that day in us-east-1a: 60 Gb $1.1042/h, 90 Gb $1.1013/h.

| Reads | pbcall time  | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **4:03 min** | **$0.075**   | 13 GiB      |
| 90 Gb | **4:33 min** | **$0.083**   | 17 GiB      |

The whole instance, from launch to shutdown: 60 Gb 4:41 min ($0.086), 90 Gb 5:18 min ($0.097). That is start, fetch of
the BAM, reference and pbcall from S3, the pbcall run and the upload of the VCF to S3.

## Same calls everywhere

256 and 64 threads (Fastest and Cheapest) give the same records. Records md5 (`zcat hg002.vcf.gz | grep -v '^#' | md5sum`):

- 60 Gb: `be7c2e6b89a5e830c78c1e06c2011651`
- 90 Gb: `6809fb3bb0bc7fe4d08fa159793088fe`

- Phasing (60 Gb): 2,996,310 of the 3,028,835 heterozygous PASS records are phased
  (`bcftools view -H -f PASS -g het hg002.vcf.gz`, a `|` in GT).
- Accuracy: [Accuracy](accuracy.md) (workflows A and B).

## With the assembly and the lift

As in the [Lift](pbalign.md#lift), pbcall reads two inputs:

- the lifted BAM;
- with `--asm-bam`, the contigs of both haplotypes on GRCh38 (the sorted contig BAMs).

It then uses its model for calls with an assembly.

### Fastest

| Reads | pbcall time  | Peak memory | Records   |
| ----- | ------------ | ----------- | --------- |
| 60 Gb | **1:23 min** | 38 GiB      | 6,496,580 |
| 90 Gb | **1:35 min** | 49 GiB      | 6,655,327 |

### Cheapest

AWS EC2 m7a.16xlarge spot instance (`-j 64`), us-east-1a, 2026-12-11, spot price $1.1042/h. The whole chain after the
assembly ran on one instance, one step after the other. Compute cost in bold.

| Step                    | 60 Gb                         | 90 Gb                          |
| ----------------------- | ----------------------------- | ------------------------------ |
| Contigs hap1 on GRCh38  | 45 s (**$0.014**), 64 GiB     | 2:51 min (**$0.053**), 104 GiB |
| Contigs hap2 on GRCh38  | 58 s (**$0.018**), 68 GiB     | 1:37 min (**$0.030**), 108 GiB |
| Index of hap1 + hap2    | 12 s (**$0.004**), 21 GiB     | 12 s (**$0.004**), 20 GiB      |
| Lift, sorted BAM        | 2:07 min (**$0.039**), 63 GiB | 2:47 min (**$0.051**), 71 GiB  |
| pbcall with `--asm-bam` | 4:17 min (**$0.079**), 21 GiB | 4:33 min (**$0.084**), 33 GiB  |
| **Sum of the steps**    | **8:19 min ($0.154)**         | **12:00 min ($0.222)**         |

Records md5 (Fastest):

- 60 Gb: `9448166a6c69ec55492cfbfab586ec2f`
- 90 Gb: `e81b733e5410d7dbe5de98dfbb19e406`

```bash
pbcall -j 64 --haploid-xy --asm-bam hap1.bam,hap2.bam \
    human_GRCh38_no_alt_analysis_set.fasta lifted.bam hg002.vcf.gz
```

```bash
pbcall -j 64 --haploid-xy human_GRCh38_no_alt_analysis_set.fasta aligned.bam hg002.vcf.gz
```


[Back to the overview](../README.md)
