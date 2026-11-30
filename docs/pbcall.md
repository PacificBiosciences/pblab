# pbcall

> **Preview metrics**: pbcall is not part of the release. This page shows what it does today. Its models were trained
> with this HG002 read set, on every chromosome but chr20 ([Accuracy](accuracy.md)).

Variant caller for PacBio HiFi: the SNVs, indels and structural variants of one sample, phased, in one VCF. In: a
sorted BAM with index. Out: a VCF.

All numbers: HG002 (PacBio Revio, SPRQ-Nx chemistry, public data), 60 and 90 Gb of HiFi reads, GRCh38.

- Input: the sorted [pbalign](pbalign.md) BAM.
- `--haploid-xy`, because HG002 is male.
- The haplotype panel of pbcall: 221 samples, without HG002 and its parents.

## Fastest

One AMD EPYC 9755 CPU (128 cores + SMT), `-j 256`. With `--device gpu`, also one RTX PRO 6000.

| Reads | Device | pbcall time  | Peak memory | Records   |
| ----- | ------ | ------------ | ----------- | --------- |
| 60 Gb | GPU    | **1:22 min** | 52 GiB      | 6,458,084 |
| 60 Gb | CPU    | **1:54 min** | 49 GiB      | 6,458,084 |
| 90 Gb | GPU    | **1:22 min** | 69 GiB      | 6,601,486 |
| 90 Gb | CPU    | **2:15 min** | 61 GiB      | 6,601,486 |

## Cheapest

AWS EC2 m7a.16xlarge spot instance (64 cores, 256 GiB, `--device cpu -j 64`), us-east-1c, 2026-11-30. Compute cost:
the pbcall run at the spot price of that day ($0.8653/h).

| Reads | pbcall time  | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **5:38 min** | **$0.081**   | 27 GiB      |
| 90 Gb | **6:40 min** | **$0.096**   | 37 GiB      |

The whole instance, from launch to shutdown: 60 Gb 6:41 min ($0.096), 90 Gb 7:23 min ($0.106). That is start, fetch of
the BAM, reference, pbcall and panel from S3, the pbcall run and the upload of the VCF to S3.

## Same calls everywhere

GPU and CPU, 256 and 64 threads: all give the same records. Only the header lines with the command line and the panel
path differ. Records md5 (`zcat hg002.vcf.gz | grep -v '^#' | md5sum`):

- 60 Gb: `f56b567dac3ba9105437a408d75b47e5`
- 90 Gb: `05a6b4c7ce5f3ff0ed8dcfd28447829d`

- Phasing (60 Gb): 2,978,849 of the 3,004,872 heterozygous PASS records are phased
  (`bcftools view -H -f PASS -g het hg002.vcf.gz`, a `|` in GT).
- Accuracy: [Accuracy](accuracy.md) (workflows A and B).

## With the assembly and the lift

As in the [Lift](pbalign.md#lift), pbcall reads two inputs:

- the lifted BAM;
- with `--asm-bam`, the contigs of both haplotypes on GRCh38 (the sorted contig BAMs).

It then uses its model for calls with an assembly.

### Fastest

| Reads | Device | pbcall time  | Peak memory | Records   |
| ----- | ------ | ------------ | ----------- | --------- |
| 60 Gb | GPU    | **1:27 min** | 62 GiB      | 6,503,578 |
| 60 Gb | CPU    | **2:02 min** | 59 GiB      | 6,503,578 |
| 90 Gb | GPU    | **1:33 min** | 80 GiB      | 6,647,114 |
| 90 Gb | CPU    | **2:25 min** | 70 GiB      | 6,647,114 |

### Cheapest

AWS EC2 m7a.16xlarge spot instance (`--device cpu -j 64`), us-east-1c, 2026-11-30, spot price $0.8653/h. The whole chain
after the assembly ran on one instance, one step after the other. Compute cost in bold.

| Step                    | 60 Gb                         | 90 Gb                          |
| ----------------------- | ----------------------------- | ------------------------------ |
| Contigs hap1 on GRCh38  | 1:15 min (**$0.018**), 64 GiB | 3:40 min (**$0.053**), 113 GiB |
| Contigs hap2 on GRCh38  | 1:41 min (**$0.024**), 67 GiB | 1:58 min (**$0.029**), 113 GiB |
| Index of hap1 + hap2    | 12 s (**$0.003**), 21 GiB     | 14 s (**$0.003**), 22 GiB      |
| Lift, sorted BAM        | 2:35 min (**$0.037**), 61 GiB | 3:33 min (**$0.051**), 65 GiB  |
| pbcall with `--asm-bam` | 6:10 min (**$0.089**), 35 GiB | 6:50 min (**$0.099**), 46 GiB  |
| **Whole instance**      | **12:43 min ($0.184)**        | **17:09 min ($0.247)**         |

The records are the same on the GPU and the CPU (Fastest) and in the cloud with 64 threads:

- 60 Gb: `9e02506cfc549a5f897143823e5ba9f7`
- 90 Gb: `2b5de83cda8600bc85b8e2ad7a0708ff`

```bash
pbcall call -j 64 --haploid-xy --panel pbcall.panel --asm-bam hap1.bam,hap2.bam \
    human_GRCh38_no_alt_analysis_set.fasta lifted.bam hg002.vcf.gz
```

```bash
pbcall call -j 64 --haploid-xy --panel pbcall.panel human_GRCh38_no_alt_analysis_set.fasta aligned.bam hg002.vcf.gz
```

- Without `--panel`, pbcall looks for the panel at `share/pbcall/pbcall.panel` next to its binary.
- `--device cpu` or `gpu` chooses where the read likelihoods run. Both give the same VCF.

[Back to the overview](../README.md)
