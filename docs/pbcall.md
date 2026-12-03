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
| 60 Gb | **1:53 min** | 49 GiB      | 6,450,092 |
| 90 Gb | **2:14 min** | 63 GiB      | 6,618,962 |

## Cheapest

AWS EC2 m7a.16xlarge spot instance (64 cores, 256 GiB, `-j 64`), 2026-12-03. Compute cost: the pbcall run at the spot
price of that day: 60 Gb in us-east-1c ($1.0286/h), 90 Gb in us-east-1a ($1.0684/h).

| Reads | pbcall time  | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **5:29 min** | **$0.094**   | 27 GiB      |
| 90 Gb | **6:39 min** | **$0.118**   | 36 GiB      |

The whole instance, from launch to shutdown: 60 Gb 6:06 min ($0.105), 90 Gb 7:22 min ($0.131). That is start, fetch of
the BAM, reference and pbcall from S3, the pbcall run and the upload of the VCF to S3.

## Same calls everywhere

256 and 64 threads (Fastest and Cheapest) give the same records. Records md5 (`zcat hg002.vcf.gz | grep -v '^#' | md5sum`):

- 60 Gb: `77fc4d5b98a0434c5ab03b2c267c13fc`
- 90 Gb: `df13cc269fe74369ba0ef5913911da63`

- Phasing (60 Gb): 2,978,661 of the 3,004,741 heterozygous PASS records are phased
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
| 60 Gb | **2:01 min** | 58 GiB      | 6,487,457 |
| 90 Gb | **2:24 min** | 72 GiB      | 6,658,949 |

### Cheapest

AWS EC2 m7a.16xlarge spot instance (`-j 64`), us-east-1b, 2026-12-03, spot price $1.3401/h. The whole chain after the
assembly ran on one instance, one step after the other. Compute cost in bold.

| Step                    | 60 Gb                         | 90 Gb                          |
| ----------------------- | ----------------------------- | ------------------------------ |
| Contigs hap1 on GRCh38  | 48 s (**$0.018**), 65 GiB     | 2:54 min (**$0.065**), 106 GiB |
| Contigs hap2 on GRCh38  | 59 s (**$0.022**), 69 GiB     | 1:38 min (**$0.036**), 108 GiB |
| Index of hap1 + hap2    | 13 s (**$0.005**), 21 GiB     | 12 s (**$0.005**), 20 GiB      |
| Lift, sorted BAM        | 2:06 min (**$0.047**), 61 GiB | 2:56 min (**$0.066**), 63 GiB  |
| pbcall with `--asm-bam` | 5:57 min (**$0.133**), 35 GiB | 6:47 min (**$0.152**), 47 GiB  |
| **Sum of the steps**    | **10:03 min ($0.225)**        | **14:28 min ($0.323)**         |

Records md5 (Fastest):

- 60 Gb: `2fe2aef97715202820bf7ffaac288d0b`
- 90 Gb: `642582af6df92e2a1d09fd65c2cdd749`

```bash
pbcall -j 64 --haploid-xy --asm-bam hap1.bam,hap2.bam \
    human_GRCh38_no_alt_analysis_set.fasta lifted.bam hg002.vcf.gz
```

```bash
pbcall -j 64 --haploid-xy human_GRCh38_no_alt_analysis_set.fasta aligned.bam hg002.vcf.gz
```


[Back to the overview](../README.md)
