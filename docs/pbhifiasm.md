# pbhifiasm

HiFi assembler: a reimplementation of hifiasm, tuned for speed.

- In: HiFi reads as BAM, FASTA or FASTQ.
- Out: the contigs of each haplotype as GFA, named as hifiasm names them: `<prefix>.bp.hap1.p_ctg.gfa` and
  `<prefix>.bp.hap2.p_ctg.gfa`.

## Human genome

HG002 ([public PacBio Revio data, SPRQ-Nx chemistry](reproduce.md#3-data)): [60 and 90 Gb](reproduce.md#4-read-sets) of HiFi reads.

### Fastest

One AMD EPYC 9755 CPU (128 cores + SMT), `-j 256`. One warmup run per data set, then one timed run
([Method](method.md)).

| Reads | Time         | CPU time | Peak memory |
| ----- | ------------ | -------- | ----------- |
| 60 Gb | **1:25 min** | 5.1 h    | 89 GiB      |
| 90 Gb | **2:39 min** | 10.1 h   | 123 GiB     |

The contigs (the warmup run gave the same):

| Reads | Haplotype | Contigs | Length  | N50     |
| ----- | --------- | ------- | ------- | ------- |
| 60 Gb | hap1      | 1,629   | 3.01 Gb | 7.6 Mb  |
| 60 Gb | hap2      | 1,387   | 2.92 Gb | 8.0 Mb  |
| 90 Gb | hap1      | 313     | 3.07 Gb | 78.6 Mb |
| 90 Gb | hap2      | 278     | 2.92 Gb | 71.0 Mb |

### Cheapest

AWS EC2 m7a.16xlarge spot instances (64 cores, 256 GiB, `-j 64`), us-east-1c, 2026-11-30, with the pbhifiasm of
release 20261130b (0de7573; the same contigs as this release, at the same speed). The mean of 2 instances per data set.
Compute cost: the pbhifiasm run at the spot price of that day ($0.8653/h). The contigs are the same as those of Fastest
above (same md5s).

| Reads | pbhifiasm time | Compute cost | Peak memory |
| ----- | -------------- | ------------ | ----------- |
| 60 Gb | **3:56 min**   | **$0.057**   | 79 GiB      |
| 90 Gb | **7:54 min**   | **$0.114**   | 113 GiB     |

The whole instance, from launch to shutdown: 60 Gb 5:42 min ($0.082), 90 Gb 9:45 min ($0.140). That is start, fetch of
the reads and pbhifiasm from S3, the assembly and the upload of the contig GFAs to S3.

The contigs on GRCh38: [pbalign, Contig Alignment](pbalign.md#contig-alignment).

### Less memory

The option `--memory-preset` trades time for memory:

- `FAST_MODE` (the default): the fastest mode.
- `LOW_MEMORY`: about half the memory, at about 2x the time.
- `ULTRA_LOW_MEMORY`: the smallest memory, at about 2.6x the time.

60 Gb, one AMD EPYC 9755 CPU (128 cores + SMT), `-j 256`. One timed run per row, 2026-12-01.

| pbhifiasm                       | Time         | CPU time | Peak memory |
| ------------------------------- | ------------ | -------- | ----------- |
| Release 20261130b (0de7573)     | **1:26 min** | 5.1 h    | 102 GiB     |
| This release, `FAST_MODE`       | **1:25 min** | 5.1 h    | 89 GiB      |
| This release, `LOW_MEMORY`      | **2:42 min** | 9.4 h    | 49 GiB      |
| This release, `ULTRA_LOW_MEMORY`| **3:46 min** | 11.2 h   | 40 GiB      |

```bash
pbhifiasm -j 256 --memory-preset LOW_MEMORY -o hg002.60G hg002.60G.reads.bam
```

## Reproduce

The read sets: [Reproduce](reproduce.md), sections 1 and 4.

```bash
pbhifiasm -j 256 -o hg002.60G hg002.60G.reads.bam         # writes hg002.60G.bp.hap{1,2}.p_ctg.gfa
for h in hap1 hap2; do                                    # the contigs of each haplotype as FASTA
    awk -F'\t' '$1 == "S" {print ">"$2; print $3}' hg002.60G.bp.$h.p_ctg.gfa > hg002.60G.$h.fa
done
md5sum hg002.60G.hap1.fa hg002.60G.hap2.fa
```

| Check         | 60 Gb                              | 90 Gb                              |
| ------------- | ---------------------------------- | ---------------------------------- |
| `hap1.fa` md5 | `5299cd3bef1c3f4e37c1e74d2189ce47` | `48e12f68ea5e32658237bec2fe16fce9` |
| `hap2.fa` md5 | `31f1908aa8ec9d1a8c4a1f9adf2a91cd` | `8e5e07ee54eff4952fc0ac7cc27bff88` |

The same reads and the same binary give the same contigs. The warmup and the timed run of Fastest and the Cheapest runs
with 64 threads all match.

Download: release [20261201b](../README.md#downloads).

[Back to the overview](../README.md)
