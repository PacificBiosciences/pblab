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
| 60 Gb | **1:19 min** | 33 GiB      | 6,476,534 |
| 90 Gb | **1:39 min** | 40 GiB      | 6,643,638 |

## Cheapest

AWS EC2 m7a.16xlarge spot instance (64 cores, 256 GiB, `-j 64`), 2026-12-31. Compute cost: the pbcall run at the spot
price of that day in us-east-1c ($1.3737/h).

| Reads | pbcall time  | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **3:00 min** | **$0.069**   | 13 GiB      |
| 90 Gb | **3:36 min** | **$0.083**   | 15 GiB      |

The whole instance, from launch to shutdown: 60 Gb 3:37 min ($0.083), 90 Gb 4:19 min ($0.099). That is start, fetch of
the BAM, reference and pbcall from S3, the pbcall run and the upload of the VCF to S3.

## Same calls everywhere

256 and 64 threads (Fastest and Cheapest) give the same records. Records md5 (`zcat hg002.vcf.gz | grep -v '^#' | md5sum`):

- 60 Gb: `abc3b0ebff2148f6a836891a683a8cbd`
- 90 Gb: `db0a1786277c24f56f34a4181f254048`

- Phasing (60 Gb): 2,972,397 of the 3,047,979 heterozygous PASS records are phased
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
| 60 Gb | **1:19 min** | 35 GiB      | 6,560,247 |
| 90 Gb | **1:24 min** | 40 GiB      | 6,668,509 |

### Cheapest

AWS EC2 m7a.16xlarge spot instance (`-j 64`), us-east-1c, 2026-12-31, spot price $1.3737/h. The whole chain after the
assembly ran on one instance, one step after the other. Compute cost in bold. The sum leaves out the conversion of the
contig GFAs to FASTA (one `awk`, 1:11 min).

| Step                    | 60 Gb                         | 90 Gb                         |
| ----------------------- | ----------------------------- | ----------------------------- |
| Contigs hap1 on GRCh38  | 48 s (**$0.018**), 21 GiB     | 2:29 min (**$0.057**), 20 GiB |
| Contigs hap2 on GRCh38  | 59 s (**$0.023**), 22 GiB     | 1:39 min (**$0.038**), 17 GiB |
| Index of hap1 + hap2    | 7 s (**$0.003**), 17 GiB      | 8 s (**$0.003**), 17 GiB      |
| Lift, sorted BAM        | 1:20 min (**$0.030**), 49 GiB | 2:03 min (**$0.047**), 57 GiB |
| pbcall with `--asm-bam` | 2:52 min (**$0.066**), 14 GiB | 3:32 min (**$0.081**), 18 GiB |
| **Sum of the steps**    | **6:06 min ($0.140)**         | **9:50 min ($0.225)**         |

Records md5 (Fastest and Cheapest):

- 60 Gb: `4f1b66ecc229c6f3cce60cded93593fe`
- 90 Gb: `11e7843c9f9451c51f61603ce252de05`

```bash
pbcall -j 64 --haploid-xy --asm-bam hap1.bam,hap2.bam \
    human_GRCh38_no_alt_analysis_set.fasta lifted.bam hg002.vcf.gz
```

```bash
pbcall -j 64 --haploid-xy human_GRCh38_no_alt_analysis_set.fasta aligned.bam hg002.vcf.gz
```


[Back to the overview](../README.md)
