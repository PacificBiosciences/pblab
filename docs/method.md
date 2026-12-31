# Method

## Hardware

- AMD EPYC 9755 server: 2 NUMA nodes of 128 cores each, SMT, local NVMe, NVIDIA RTX PRO 6000 Blackwell Server
  Edition GPUs.
- AWS EC2, us-east-1: m7a.16xlarge (AMD EPYC 9R14, 64 cores, 256 GiB) for the CPU steps, g6.4xlarge (AMD EPYC 7R13,
  16 vCPU, 64 GiB, 1 NVIDIA L4) for pbdv.

## Setups

### Fastest

One AMD EPYC 9755 CPU of the server (one NUMA node, 128 cores + SMT, 256 vCPU), no memory limit, one run per CPU at a
time. The inputs were read into memory before the runs. Threads:

- `-j 256` for pbalign, pbhifiasm and pbcall
- `-j 128` for pbdv, with one RTX PRO 6000
- `--threads 256` for pbhappy, 64 for pbtruvari

### Cheapest

Real EC2 spot instances. Each instance:

1. starts;
2. fetches its inputs and the tool from S3 (AWS CLI with its CRT transfer client);
3. runs the tool with one thread per vCPU;
4. uploads the output to S3 and shuts down.

Inputs, outputs and scratch are in memory (m7a.16xlarge) or on local disk (g6.4xlarge). pbalign, pbhifiasm, pbcall and
pbdv each ran on their own instances. The steps of the assembly route after the assembly (contigs on GRCh38, the lift,
pbcall with the assembly) ran on one instance, one after the other.

## Runs

- pbalign, HG002 read alignment (Fastest): 1 warmup run, then 3 timed runs per row; the tables show the median.
- pbhifiasm (Fastest): 1 warmup run, then 1 timed run (90 Gb: 2 timed runs, the mean); all gave the same contigs.
- All other Fastest rows (contig alignment, lift, pbcall, pbdv, pbhappy, pbtruvari, the other genomes): one timed run
  each, after the inputs were read into memory.
- Cheapest: each instance starts cold. pbalign: the mean of 3 instances per data set; pbhifiasm: the mean of
  2 instances per data set; pbcall, pbdv and the assembly route: one instance per data set.
- Time is the wall clock of the tool's command. Peak memory is max RSS.
- Compute cost = the time of the tool's run × the spot price per hour of the instance on that day (us-east-1, the lowest
  price of the runs). It uses the exact seconds; the tables round the time to whole seconds. The tool pages also give the whole instance, from
  launch to shutdown.
- Accuracy: workflow C is the pbdv VCF of the Fastest run (RTX PRO 6000). On 2026-11-30, the L4 VCF of Cheapest differed
  from the Fastest VCF of the same BAM in the last bits of floating point; their scores differed by at most 9 variants
  (pbhappy, aardvark GT).

## Versions

Fastest and Accuracy: measured 2026-12-30; Cheapest: 2026-12-31. Release [20261230](../README.md#downloads) ships these builds:

| Tool      | Version | Commit  | Note                                                                                                                 |
| --------- | ------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| pbalign   | 26.4.99 | 6291aba |                                                                                                                      |
| pbhifiasm | 26.4.99 | 7d1f8a1 | the CPU build, with mimalloc v3; the same contigs as 20261210                                                        |
| pbdv      | 26.3.99 | 097e403 |                                                                                                                      |
| pbhappy   | 26.3.99 | 91377bb | reads IUPAC codes in the reference as N                                                                              |
| pbtruvari | 26.3.99 | c20eb62 |                                                                                                                      |
| pbsamoa   | 26.3.99 | 2924033 |                                                                                                                      |
| pbcall    | 26.4.1  | 4ad02c0 | preview metrics, not part of the release; CPU only; its panel (221 samples, without HG002, HG003, HG004) is built in |

Other tools: bcftools 1.23, aardvark v1.2.0 ([Reproduce](reproduce.md#2-software)).

[Back to the overview](../README.md)
