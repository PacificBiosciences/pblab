# pbdv

A reimplementation of DeepVariant 1.10.0 (PACBIO model) in C++ and CUDA, written after reading the DeepVariant source. BAM in, VCF and gVCF out.

All numbers: HG002 (PacBio Revio, SPRQ-Nx chemistry, public data), 60 and 90 Gb of HiFi reads, GRCh38. The input is the
sorted pbalign BAM.

## Fastest

One AMD EPYC 9755 CPU, 128 cores + SMT, one RTX PRO 6000, `-j 128`.

| Reads | pbdv time | Peak memory |
| ----- | --------- | ----------- |
| 60 Gb | **32 s**  | 69 GiB      |
| 90 Gb | **34 s**  | 88 GiB      |

## Cheapest

AWS EC2 g6.4xlarge spot instance (16 vCPU, 64 GiB, 1 NVIDIA L4, `-j 16`), 2026-12-31. Compute cost: the pbdv run at the
spot price of that day: $0.8671/h in us-east-1a.

| Reads | pbdv time    | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **3:26 min** | **$0.050**   | 31 GiB      |
| 90 Gb | **4:15 min** | **$0.061**   | 37 GiB      |

The whole instance, from launch to shutdown: 60 Gb 5:27 min ($0.079), 90 Gb 6:33 min ($0.095). That is start, fetch from
S3, the pbdv run and the upload of the VCF and gVCF to S3. The 16 vCPU were 84% busy during pbdv.

- Accuracy: [Accuracy](accuracy.md) (workflow C, the VCF of Fastest).
- GPU models can differ in the last bits of floating point. So the VCF of an L4 is not byte-identical to the VCF of an
  RTX PRO 6000.

```bash
pbdv run --device gpu --gpu-id 0 -j 128 --ref human_GRCh38_no_alt_analysis_set.fasta \
    --output-vcf small.vcf --output-gvcf small.g.vcf aligned.bam
```

Download: release [20261231](../README.md#downloads).

[Back to the overview](../README.md)
