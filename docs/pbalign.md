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
| HIFI   | **1.0 s** | 10 GiB      | 2.9 GB |

**60 Gb**

| Format | Sorted      | Time     | Peak memory | Output  |
| ------ | ----------- | -------- | ----------- | ------- |
| BAM    | no          | **12 s** | 10 GiB      | 29.2 GB |
| BAM    | yes, + BAI  | **16 s** | 46 GiB      | 28.7 GB |
| CRAM   | no          | **17 s** | 19 GiB      | 8.4 GB  |
| CRAM   | yes, + CRAI | **22 s** | 46 GiB      | 8.5 GB  |

**90 Gb**

| Format | Sorted      | Time     | Peak memory | Output  |
| ------ | ----------- | -------- | ----------- | ------- |
| BAM    | no          | **18 s** | 10 GiB      | 43.6 GB |
| BAM    | yes, + BAI  | **24 s** | 59 GiB      | 43.0 GB |
| CRAM   | no          | **23 s** | 20 GiB      | 12.5 GB |
| CRAM   | yes, + CRAI | **31 s** | 62 GiB      | 12.7 GB |

### Cheapest

The sorted BAM + BAI on AWS EC2 m7a.16xlarge spot instances (64 cores, 256 GiB, `-j 64`), us-east-1, 2026-12-31. The
mean of 3 instances each. Compute cost: the pbalign run at the lowest spot price of that day ($1.3737/h, us-east-1c); two of
the 60 Gb instances ran in other zones ($1.39/h and $1.87/h). The records are the same as those of Fastest above.

| Reads | pbalign time | Compute cost | Peak memory |
| ----- | ------------ | ------------ | ----------- |
| 60 Gb | **49 s**     | **$0.019**   | 39 GiB      |
| 90 Gb | **1:13 min** | **$0.028**   | 52 GiB      |

The whole instance, from launch to shutdown: 60 Gb 1:31 min ($0.035), 90 Gb 2:05 min ($0.048). That is start, fetch of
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
| ladybug   | 42 Gb  | 0.5 Gb  | 0.3 s | 2 GiB        | **29 s**     | 1.6 h    | 12 GiB       |
| oak       | 86 Gb  | 0.8 Gb  | 0.4 s | 3 GiB        | **23 s**     | 1.5 h    | 10 GiB       |
| maize     | 70 Gb  | 2.2 Gb  | 1.2 s | 8 GiB        | **16 s**     | 1.0 h    | 12 GiB       |
| mouse     | 140 Gb | 2.7 Gb  | 1.1 s | 9 GiB        | **45 s**     | 2.4 h    | 13 GiB       |
| wheat     | 62 Gb  | 14.7 Gb | 5.3 s | 44 GiB       | **3:13 min** | 0.6 h    | 32 GiB       |
| redwood   | 31 Gb  | 47.7 Gb | 21 s  | 201 GiB      | **1:33 min** | 0.3 h    | 52 GiB       |
| mistletoe | 104 Gb | 94.3 Gb | 44 s  | 255 GiB      | **26 s**     | 1.2 h    | 149 GiB      |
| colo829   | 260 Gb | 3.1 Gb  | 1.0 s | 10 GiB       | **49 s**     | 2.1 h    | 11 GiB       |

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

## Human transcripts

WTC11 cells, Kinnex full-length RNA, public PacBio Revio data: the FLNC reads of
[day0-rep1](https://downloads.pacbcloud.com/public/dataset/Kinnex-bulk-2023-WTC11/day0-rep1/2-FLNC/), 52,349,087 reads.
Reference: GRCh38 no-alt analysis set. Annotation: [GENCODE v50](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_50/gencode.v50.primary_assembly.annotation.gtf.gz),
primary assembly (md5 `289b91e5e95e8b0450d223246f10a12e`).

### Accuracy

**Simulated reads, known origin.** 485,169 HiFi reads from the GENCODE v50 transcripts, made with `simulate.sh human 500000 hifi` of the
[spearfish-splice-paper-scripts](https://github.com/COMBINE-lab/spearfish-splice-paper-scripts) (28539c9) and scored with
`eval/eval_splice.py`. The reads have no fixed strand, so pbalign ran with `--splice-strand both`; the reference is the GENCODE
primary assembly.

| Measure                                                | Without annotation | With GENCODE |
| ------------------------------------------------------ | ------------------ | ------------ |
| Reads at the correct locus                             | 99.22%             | 99.34%       |
| Reads with every junction exact                        | 95.34%             | 98.16%       |
| Junction precision                                     | 99.60%             | 99.76%       |
| Junction recall                                        | 99.00%             | 99.61%       |
| Recall of inner exons under 10 bp                      | 54.76%             | 98.41%       |
| Recall of inner exons of 10–19 bp                      | 96.70%             | 99.71%       |
| Recall of the junction to a last exon part under 10 bp | 2.05%              | 64.43%       |
| Recall of the junction to a last exon part of 10–19 bp | 72.93%             | 97.95%       |

**Real reads.** The real-read measures of the spearfish paper scripts
([spearfish-splice-paper-scripts](https://github.com/COMBINE-lab/spearfish-splice-paper-scripts) 28539c9,
`eval/annot.py`), primary records:

| Annotation | Reads mapped | Spliced reads | Junctions in GENCODE | Spliced reads with all junctions in GENCODE |
| ---------- | ------------ | ------------- | -------------------- | ------------------------------------------- |
| none       | 45,902,674   | 37,848,433    | 99.37%               | **95.92%**                                  |
| GENCODE    | 45,902,674   | 37,874,266    | 99.38%               | **96.03%**                                  |

The library holds spike-ins (Lexogen SIRV-Set 4). They are not in GRCh38 and stay unmapped.

### Fastest

Same setup as Fastest above: one AMD EPYC 9755 CPU, `-j 256`, one warmup run, then 3 timed runs per row, median.

**Index of GRCh38** (once per reference)

| Preset     | Time      | Peak memory | Index  |
| ---------- | --------- | ----------- | ------ |
| TRANSCRIPT | **1.3 s** | 15 GiB      | 4.4 GB |

**52.3 M FLNC reads**

| Annotation | Sorted     | Time         | CPU time | Peak memory | Output  |
| ---------- | ---------- | ------------ | -------- | ----------- | ------- |
| none       | no         | **2:16 min** | 8.9 h    | 11 GiB      | 57.7 GB |
| none       | yes, + BAI | **2:31 min** | 8.7 h    | 64 GiB      | 39.5 GB |
| GENCODE    | no         | **3:04 min** | 12.2 h   | 11 GiB      | 57.7 GB |
| GENCODE    | yes, + BAI | **3:22 min** | 12.2 h   | 64 GiB      | 39.5 GB |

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
| CONTIG | **1.1 s** | 13 GiB      | 3.8 GB |

### Fastest

Same setup as Fastest above.

**60 Gb**

| Haplotype | Format | Sorted      | Time     | Peak memory | Output |
| --------- | ------ | ----------- | -------- | ----------- | ------ |
| hap1      | BAM    | no          | **17 s** | 41 GiB      | 0.9 GB |
| hap1      | BAM    | yes, + BAI  | **18 s** | 41 GiB      | 0.9 GB |
| hap1      | CRAM   | no          | **18 s** | 40 GiB      | 0.1 GB |
| hap1      | CRAM   | yes, + CRAI | **24 s** | 41 GiB      | 0.1 GB |
| hap2      | BAM    | no          | **16 s** | 38 GiB      | 0.9 GB |
| hap2      | BAM    | yes, + BAI  | **17 s** | 41 GiB      | 0.9 GB |
| hap2      | CRAM   | no          | **20 s** | 36 GiB      | 0.1 GB |
| hap2      | CRAM   | yes, + CRAI | **23 s** | 41 GiB      | 0.1 GB |

**90 Gb**

| Haplotype | Format | Sorted      | Time         | Peak memory | Output |
| --------- | ------ | ----------- | ------------ | ----------- | ------ |
| hap1      | BAM    | no          | **1:01 min** | 33 GiB      | 1.1 GB |
| hap1      | BAM    | yes, + BAI  | **1:02 min** | 38 GiB      | 1.1 GB |
| hap1      | CRAM   | no          | **1:08 min** | 34 GiB      | 0.3 GB |
| hap1      | CRAM   | yes, + CRAI | **1:13 min** | 37 GiB      | 0.3 GB |
| hap2      | BAM    | no          | **21 s**     | 32 GiB      | 1.1 GB |
| hap2      | BAM    | yes, + BAI  | **23 s**     | 33 GiB      | 1.1 GB |
| hap2      | CRAM   | no          | **23 s**     | 38 GiB      | 0.3 GB |
| hap2      | CRAM   | yes, + CRAI | **32 s**     | 32 GiB      | 0.3 GB |

### Cheapest

AWS EC2 m7a.16xlarge spot instance (64 cores, 256 GiB, `-j 64`, `--max-memory 64G`), sorted BAM, us-east-1c, 2026-12-31,
spot price $1.3737/h. This is the instance of the assembly route; it then runs the lift and
[pbcall](pbcall.md#with-the-assembly-and-the-lift). Compute cost in bold, peak memory after the comma.

| Step | 60 Gb                     | 90 Gb                         |
| ---- | ------------------------- | ----------------------------- |
| hap1 | 48 s (**$0.018**), 21 GiB | 2:29 min (**$0.057**), 20 GiB |
| hap2 | 59 s (**$0.023**), 22 GiB | 1:39 min (**$0.038**), 17 GiB |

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

| Reads | Placed through the contigs | Share |
| ----- | -------------------------- | ----- |
| 60 Gb | 3,457,875 of 3,695,102     | 93.6% |
| 90 Gb | 5,191,915 of 5,542,653     | 93.7% |

### Fastest

Same setup as Fastest above.

| Reads | Step                   | Time      | Peak memory | Output  |
| ----- | ---------------------- | --------- | ----------- | ------- |
| 60 Gb | Index of hap1 + hap2   | **2.6 s** | 20 GiB      | 6.9 GB  |
| 60 Gb | Lift, sorted BAM + BAI | **26 s**  | 57 GiB      | 28.7 GB |
| 90 Gb | Index of hap1 + hap2   | **2.5 s** | 20 GiB      | 6.9 GB  |
| 90 Gb | Lift, sorted BAM + BAI | **38 s**  | 70 GiB      | 42.9 GB |

### Cheapest

The same instances as the contigs above, one step after the other. Compute cost in bold.

| Step                   | 60 Gb                         | 90 Gb                         |
| ---------------------- | ----------------------------- | ----------------------------- |
| Index of hap1 + hap2   | 7 s (**$0.003**), 17 GiB      | 8 s (**$0.003**), 17 GiB      |
| Lift, sorted BAM + BAI | 1:20 min (**$0.030**), 49 GiB | 2:03 min (**$0.047**), 57 GiB |

All steps, with pbcall after the lift: [pbcall](pbcall.md#with-the-assembly-and-the-lift).

```bash
cat hap1.fa hap2.fa > contigs.fa
pbalign index -j 256 contigs.fa contigs.pai
pbalign align -j 256 --sort --assembly-index contigs.pai --assembly-bam hap1.bam,hap2.bam GRCh38.pai reads.bam lifted.bam
```

Download: release [20261230](../README.md#downloads).

[Back to the overview](../README.md)
