# pbalign

HiFi mapper and aligner. Writes BAM or CRAM, unsorted or sorted with index.

# HiFi Read Alignment

## Human genome

HG002 ([public PacBio Revio data, SPRQ-Nx chemistry](reproduce.md#3-data)): [60 and 90 Gb](reproduce.md#4-read-sets) of HiFi reads aligned to GRCh38.

### Fastest

One AMD EPYC 9755 CPU (128 cores + SMT), `-j 256`. One warmup run, then 3 timed runs per row; the tables show the
median ([Method](method.md)).

**Index of GRCh38** (once per reference)

| Preset | Time      | Peak memory | Index  |
| ------ | --------- | ----------- | ------ |
| HIFI   | **2.2 s** | 11 GiB      | 5.3 GB |

**60 Gb**

| Format | Sorted      | Time     | Peak memory | Output  |
| ------ | ----------- | -------- | ----------- | ------- |
| BAM    | no          | **18 s** | 11 GiB      | 29.4 GB |
| BAM    | yes, + BAI  | **25 s** | 59 GiB      | 28.9 GB |
| CRAM   | no          | **18 s** | 22 GiB      | 8.5 GB  |
| CRAM   | yes, + CRAI | **27 s** | 59 GiB      | 8.6 GB  |

**90 Gb**

| Format | Sorted      | Time     | Peak memory | Output  |
| ------ | ----------- | -------- | ----------- | ------- |
| BAM    | no          | **27 s** | 11 GiB      | 43.8 GB |
| BAM    | yes, + BAI  | **37 s** | 78 GiB      | 43.2 GB |
| CRAM   | no          | **28 s** | 23 GiB      | 12.6 GB |
| CRAM   | yes, + CRAI | **40 s** | 78 GiB      | 12.8 GB |

### Cheapest

The sorted BAM + BAI on AWS EC2 m7a.16xlarge spot instances (64 cores, 256 GiB, `-j 64`), us-east-1c, 2026-12-03. The
mean of 3 instances each. Compute cost: the pbalign run at the spot price of that day ($1.0286/h). The records are the
same as those of Fastest above.

| Reads | pbalign time | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **50 s**     | **$0.014**   | 52 GiB      |
| 90 Gb | **1:17 min** | **$0.022**   | 65 GiB      |

The whole instance, from launch to shutdown: 60 Gb 1:34 min ($0.027), 90 Gb 2:10 min ($0.037). That is start, fetch of
the reads, index and pbalign from S3 (AWS CLI with its CRT client), the pbalign run and the upload of the BAM + BAI to
S3.

- `--max-memory` sets the memory budget of pbalign. The default `auto` takes the RAM, the cgroup or the address-space
  limit.

```bash
pbalign index -j 256 human_GRCh38_no_alt_analysis_set.fasta GRCh38.pai  # once
pbalign align -j 256 --sort GRCh38.pai reads.bam aligned.bam            # without --sort: unsorted
```

Commands for this data set: [Reproduce](reproduce.md).

## Other genomes

Seven more species, from a 0.5 Gb insect genome to the 94 Gb mistletoe genome, two of them hexaploid plants, and a human
tumor/normal pair.

- Unsorted BAM, default options.
- The colo829 index is the GRCh38 index above.
- One AMD EPYC 9755 CPU (128 cores + SMT), `-j 256`. One warmup run per data set, then one timed run
  ([Method](method.md)).

| Set       | Reads  | Genome  | Index | Index memory | Align        | CPU time | Align memory |
| --------- | ------ | ------- | ----- | ------------ | ------------ | -------- | ------------ |
| ladybug   | 42 Gb  | 0.5 Gb  | 0.6 s | 3 GiB        | **38 s**     | 2.0 h    | 13 GiB       |
| oak       | 86 Gb  | 0.8 Gb  | 0.8 s | 4 GiB        | **32 s**     | 1.5 h    | 10 GiB       |
| maize     | 70 Gb  | 2.2 Gb  | 2.2 s | 9 GiB        | **26 s**     | 1.0 h    | 12 GiB       |
| mouse     | 140 Gb | 2.7 Gb  | 1.7 s | 9 GiB        | **47 s**     | 1.7 h    | 11 GiB       |
| wheat     | 62 Gb  | 14.7 Gb | 8.8 s | 56 GiB       | **3:15 min** | 0.7 h    | 33 GiB       |
| redwood   | 31 Gb  | 47.7 Gb | 17 s  | 215 GiB      | **1:34 min** | 0.4 h    | 58 GiB       |
| mistletoe | 104 Gb | 94.3 Gb | 49 s  | 277 GiB      | **44 s**     | 1.1 h    | 160 GiB      |
| colo829   | 260 Gb | 3.1 Gb  | 2.6 s | 12 GiB       | **1:19 min** | 2.1 h    | 11 GiB       |

Data, all public:

| Set       | Genome                                                   | Reference                                                                                   | Size                     | Reads                                                                                                                                                                                     |
| --------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ladybug   | two-spot ladybird (*Adalia bipunctata*)                  | [icAdaBipu1.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_910592335.1/)               | 0.48 Gb, 119 contigs     | Revio, 2 SMRT Cells ([1](https://downloads.pacbcloud.com/public/revio/2023Q1/ladybug-rep1/), [2](https://downloads.pacbcloud.com/public/revio/2023Q1/ladybug-rep2/))                      |
| oak       | pedunculate oak (*Quercus robur*)                        | [dhQueRobu3.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_932294415.1/)               | 0.79 Gb, 97 contigs      | Revio, 2 SMRT Cells ([1](https://downloads.pacbcloud.com/public/revio/2023Q1/oak-rep1/), [2](https://downloads.pacbcloud.com/public/revio/2023Q1/oak-rep2/))                              |
| maize     | maize B73 (*Zea mays*)                                   | [Zm-B73-REFERENCE-NAM-5.0](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_902167145.1/)   | 2.18 Gb, 687 contigs     | Revio, 1 SMRT Cell ([1](https://downloads.pacbcloud.com/public/revio/2023Q1/maize-B73-rep1/))                                                                                             |
| mouse     | mouse (*Mus musculus*)                                   | [mm39](https://hgdownload.soe.ucsc.edu/goldenPath/mm39/bigZips/)                            | 2.73 Gb, 61 contigs      | Revio, 2 SMRT Cells ([1](https://downloads.pacbcloud.com/public/revio/2023Q1/mouse-rep1/), [2](https://downloads.pacbcloud.com/public/revio/2023Q1/mouse-rep2/))                          |
| wheat     | bread wheat cv. Fielder (*Triticum aestivum*, hexaploid) | [Fielder v1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_907166925.1/)                 | 14.70 Gb, 3,795 contigs  | Sequel II HiFi, ENA ERR5863232 + ERR5863236 ([1](https://www.ebi.ac.uk/ena/browser/view/ERR5863232), [2](https://www.ebi.ac.uk/ena/browser/view/ERR5863236))                              |
| redwood   | coast redwood (*Sequoia sempervirens*, hexaploid)        | [redwood 2020 primary contigs](https://downloads.pacbcloud.com/public/dataset/redwood2020/) | 47.75 Gb, 46,991 contigs | Sequel II HiFi, SRA SRR11211695 ([1](https://www.ncbi.nlm.nih.gov/sra/SRR11211695))                                                                                                       |
| mistletoe | European mistletoe (*Viscum album*)                      | [drVisAlbu1.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963277665.1/)               | 94.26 Gb, 5,096 contigs  | Revio, 2 SMRT Cells, 2 barcodes each ([1](https://downloads.pacbcloud.com/public/revio/2023Q1/mistletoe-rep1/), [2](https://downloads.pacbcloud.com/public/revio/2023Q1/mistletoe-rep2/)) |
| colo829   | human: COLO829 tumor + COLO829BL normal, in one run      | GRCh38 no-alt analysis set                                                                  | 3.10 Gb, 195 contigs     | Revio, 1 SMRT Cell each ([1](https://downloads.pacbcloud.com/public/revio/2024Q4/WGS/COLO829/COLO829/), [2](https://downloads.pacbcloud.com/public/revio/2024Q4/WGS/COLO829/COLO829BL/))  |

```bash
pbalign index -j 256 ref.fasta ref.pai
pbalign align -j 256 ref.pai reads.fofn aligned.bam  # reads.fofn: the BAM or FASTQ files, one per line
```

# Transcript Alignment

Spliced alignment of full-length cDNA reads to the genome with `--preset TRANSCRIPT`.

- Reads in the orientation of the transcript, as Iso-Seq and Kinnex FLNC reads are. Unoriented reads:
  `--splice-strand both`.
- Optional: the introns of an annotation with `--junc-bed` (BED12).
- On full-length cDNA BAM alignment, `pbalign --preset TRANSCRIPT` runs ~27–29× faster than pbmm2 and ~46–48× faster than minimap2.

## Human transcripts

WTC11 cells, Kinnex full-length RNA, public PacBio Revio data: the FLNC reads of
[day0-rep1](https://downloads.pacbcloud.com/public/dataset/Kinnex-bulk-2023-WTC11/day0-rep1/2-FLNC/), 52,349,087 reads.
Reference: GRCh38 no-alt analysis set. Annotation: [GENCODE v50](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_50/gencode.v50.primary_assembly.annotation.gtf.gz),
primary assembly (md5 `289b91e5e95e8b0450d223246f10a12e`).

### Accuracy

The real-read measures of the spearfish paper scripts
([spearfish-splice-paper-scripts](https://github.com/COMBINE-lab/spearfish-splice-paper-scripts) 28539c9,
`eval/annot.py`), primary records:

| Annotation | Reads mapped | Spliced reads | Junctions in GENCODE | Spliced reads with all junctions in GENCODE |
| ---------- | ------------ | ------------- | -------------------- | ------------------------------------------- |
| none       | 45,902,691   | 37,827,794    | 99.36%               | **95.89%**                                  |
| GENCODE    | 45,902,691   | 37,855,807    | 99.41%               | **96.26%**                                  |

The library holds spike-ins (Lexogen SIRV-Set 4). They are not in GRCh38 and stay unmapped.

### Fastest

Same setup as Fastest above: one AMD EPYC 9755 CPU, `-j 256`, one warmup run, then 3 timed runs per row, median.

**Index of GRCh38** (once per reference)

| Preset     | Time      | Peak memory | Index  |
| ---------- | --------- | ----------- | ------ |
| TRANSCRIPT | **5.0 s** | 16 GiB      | 7.3 GB |

**52.3 M FLNC reads**

| Annotation | Sorted     | Time         | CPU time | Peak memory | Output  |
| ---------- | ---------- | ------------ | -------- | ----------- | ------- |
| none       | no         | **1:43 min** | 2.9 h    | 50 GiB      | 57.8 GB |
| none       | yes, + BAI | **1:55 min** | 3.1 h    | 123 GiB     | 39.5 GB |
| GENCODE    | no         | **1:59 min** | 3.6 h    | 50 GiB      | 57.8 GB |
| GENCODE    | yes, + BAI | **2:11 min** | 3.8 h    | 123 GiB     | 39.5 GB |

```bash
# introns of GENCODE as BED12, once (spearfish-splice-paper-scripts 28539c9, eval/gtf2bed12.py)
python3 gtf2bed12.py <(zcat gencode.v50.primary_assembly.annotation.gtf.gz) > gencode.v50.bed12
pbalign index -j 256 --preset TRANSCRIPT human_GRCh38_no_alt_analysis_set.fasta GRCh38.transcript.pai  # once
pbalign align -j 256 --preset TRANSCRIPT --sort GRCh38.transcript.pai flnc.bam aligned.bam              # without --sort: unsorted
pbalign align -j 256 --preset TRANSCRIPT --junc-bed gencode.v50.bed12 --sort GRCh38.transcript.pai flnc.bam aligned.bam
# accuracy (eval/annot.py)
samtools view -h aligned.bam | python3 annot.py gencode.v50.bed12 -
```

# Contig Alignment

## Human genome

The [pbhifiasm](pbhifiasm.md) contigs of the same HG002 read sets, one FASTA per haplotype, aligned to GRCh38 with
`--preset CONTIG`.

| Read set | Haplotype | Contigs | Length  | N50     |
| -------- | --------- | ------- | ------- | ------- |
| 60 Gb    | hap1      | 1,629   | 3.01 Gb | 7.6 Mb  |
| 60 Gb    | hap2      | 1,387   | 2.92 Gb | 8.0 Mb  |
| 90 Gb    | hap1      | 313     | 3.07 Gb | 78.6 Mb |
| 90 Gb    | hap2      | 278     | 2.92 Gb | 71.0 Mb |

**Index of GRCh38** (once per reference)

| Preset | Time      | Peak memory | Index  |
| ------ | --------- | ----------- | ------ |
| CONTIG | **3.0 s** | 14 GiB      | 6.7 GB |

### Fastest

Same setup as Fastest above.

**60 Gb**

| Haplotype | Format | Sorted      | Time     | Peak memory | Output  |
| --------- | ------ | ----------- | -------- | ----------- | ------- |
| hap1      | BAM    | no          | **28 s** | 77 GiB      | 1.0 GB  |
| hap1      | BAM    | yes, + BAI  | **29 s** | 81 GiB      | 1.0 GB  |
| hap1      | CRAM   | no          | **29 s** | 75 GiB      | 0.2 GB  |
| hap1      | CRAM   | yes, + CRAI | **28 s** | 85 GiB      | 0.2 GB  |
| hap2      | BAM    | no          | **34 s** | 69 GiB      | 0.9 GB  |
| hap2      | BAM    | yes, + BAI  | **34 s** | 76 GiB      | 0.9 GB  |
| hap2      | CRAM   | no          | **34 s** | 70 GiB      | 0.2 GB  |
| hap2      | CRAM   | yes, + CRAI | **36 s** | 77 GiB      | 0.2 GB  |

**90 Gb**

| Haplotype | Format | Sorted      | Time         | Peak memory | Output  |
| --------- | ------ | ----------- | ------------ | ----------- | ------- |
| hap1      | BAM    | no          | **2:04 min** | 117 GiB     | 1.2 GB  |
| hap1      | BAM    | yes, + BAI  | **2:03 min** | 119 GiB     | 1.2 GB  |
| hap1      | CRAM   | no          | **2:08 min** | 117 GiB     | 0.4 GB  |
| hap1      | CRAM   | yes, + CRAI | **2:09 min** | 114 GiB     | 0.4 GB  |
| hap2      | BAM    | no          | **1:09 min** | 110 GiB     | 1.1 GB  |
| hap2      | BAM    | yes, + BAI  | **1:10 min** | 113 GiB     | 1.1 GB  |
| hap2      | CRAM   | no          | **1:13 min** | 112 GiB     | 0.3 GB  |
| hap2      | CRAM   | yes, + CRAI | **1:14 min** | 111 GiB     | 0.3 GB  |

### Cheapest

AWS EC2 m7a.16xlarge spot instance (64 cores, 256 GiB, `-j 64`, `--max-memory 64G`), sorted BAM, us-east-1a, 2026-12-11,
spot price $1.1042/h. This is the instance of the assembly route; it then runs the lift and
[pbcall](pbcall.md#with-the-assembly-and-the-lift). Compute cost in bold, peak memory after the comma.

| Step | 60 Gb                         | 90 Gb                          |
| ---- | ----------------------------- | ------------------------------ |
| hap1 | 45 s (**$0.014**), 64 GiB     | 2:51 min (**$0.053**), 104 GiB |
| hap2 | 58 s (**$0.018**), 68 GiB     | 1:37 min (**$0.030**), 108 GiB |

```bash
pbalign index -j 256 --preset CONTIG human_GRCh38_no_alt_analysis_set.fasta GRCh38.contig.pai  # once
pbalign align -j 256 --preset CONTIG --sort GRCh38.contig.pai hap1.fa hap1.bam                  # without --sort: unsorted
```

# Lift

The reads aligned to GRCh38 and to the sample's own contigs (hap1 + hap2) in one pass.

- A read that the guards allow takes its place on the reference through its contig.
- The other reads keep their GRCh38 record. Every read is in the output.
- The contigs come in as the sorted contig BAMs of [Contig Alignment](#contig-alignment).

## Human genome

| Reads | Lifted                 | Not on the contigs | Outside the callable regions | Implausible | Without a reference record | Moved between chrX and chrY |
| ----- | ---------------------- | ------------------ | ---------------------------- | ----------- | -------------------------- | --------------------------- |
| 60 Gb | 3,272,570 of 3,695,102 | 124,212            | 289,792                      | 8,526       | 2                          | 0                           |
| 90 Gb | 4,962,516 of 5,542,653 | 242,051            | 325,170                      | 12,913      | 3                          | 0                           |

### Fastest

Same setup as Fastest above.

| Reads | Step                   | Time         | Peak memory | Output   |
| ----- | ---------------------- | ------------ | ----------- | -------- |
| 60 Gb | Index of hap1 + hap2   | **3.9 s**    | 26 GiB      | 11.3 GB  |
| 60 Gb | Lift, sorted BAM + BAI | **1:06 min** | 74 GiB      | 28.9 GB  |
| 90 Gb | Index of hap1 + hap2   | **4.1 s**    | 26 GiB      | 11.4 GB  |
| 90 Gb | Lift, sorted BAM + BAI | **1:29 min** | 91 GiB      | 43.2 GB  |

### Cheapest

The same instances as the contigs above, one step after the other. Compute cost in bold.

| Step                   | 60 Gb                         | 90 Gb                         |
| ---------------------- | ----------------------------- | ----------------------------- |
| Index of hap1 + hap2   | 12 s (**$0.004**), 21 GiB     | 12 s (**$0.004**), 20 GiB     |
| Lift, sorted BAM + BAI | 2:07 min (**$0.039**), 63 GiB | 2:47 min (**$0.051**), 71 GiB |

All steps, with pbcall after the lift: [pbcall](pbcall.md#with-the-assembly-and-the-lift).

```bash
cat hap1.fa hap2.fa > contigs.fa
pbalign index -j 256 contigs.fa contigs.pai
pbalign align -j 256 --sort --assembly-index contigs.pai --assembly-bam hap1.bam,hap2.bam GRCh38.pai reads.bam lifted.bam
```

Download: release [20261210](../README.md#downloads).

[Back to the overview](../README.md)
