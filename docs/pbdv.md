# pbdv

A reimplementation of DeepVariant 1.10.0 (PACBIO model) in C++ and CUDA, written after reading the DeepVariant source. BAM in, VCF and gVCF out.

All numbers: HG002 (PacBio Revio, SPRQ-Nx chemistry, public), 60 and 90 Gb of HiFi reads, GRCh38; the input is the sorted
pbalign BAM.

## Fastest

One AMD EPYC 9755 CPU, 128 cores + SMT, one RTX PRO 6000, `-j 128`.

| Reads | pbdv time | Peak memory |
| ----- | --------- | ----------- |
| 60 Gb | **29 s**  | 81 GiB      |
| 90 Gb | **33 s**  | 93 GiB      |

## Cheapest

AWS EC2 g6.4xlarge spot instance (16 vCPU, 64 GiB, 1 NVIDIA L4, `-j 16`), 2026-11-30, at the spot price of that day:
60 Gb in us-east-1d ($0.9926/h), 90 Gb in us-east-1f ($1.0430/h).
Compute cost: the pbdv run itself at the spot price of the instance.

| Reads | pbdv time    | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **3:39 min** | **$0.060**   | 35 GiB      |
| 90 Gb | **4:27 min** | **$0.077**   | 42 GiB      |

The whole instance, from launch to shutdown (start, fetch from S3, pbdv, upload of the VCF and gVCF to S3):
60 Gb 5:33 min ($0.092), 90 Gb 6:37 min ($0.115). The 16 vCPU were 82-85% busy during pbdv.

- Accuracy: [Accuracy](accuracy.md) (workflow C, the VCF of Fastest).
- GPU models can differ in the last bits of floating point, so the VCF of an L4 is not byte-identical to the VCF of an RTX PRO 6000.

```bash
pbdv run --device gpu --gpu-id 0 -j 128 --ref human_GRCh38_no_alt_analysis_set.fasta \
    --output-vcf small.vcf --output-gvcf small.g.vcf aligned.bam
```

Download: release [20261126b](../README.md#downloads).

[Back to the overview](../README.md)
