<img src="docs/img/pblab-header-stages.png" alt="pblab: assemble, align, call" width="100%">

> [!IMPORTANT]
> **Early access.** pblab is a research project by Armin Töpfer, Advanced Platform Development, PacBio. The tools are
> experiments in fast HiFi analysis. They are tested on public data, and they still change from release to release.
> They are not supported PacBio products.
>
> For questions, bug reports and results, open an [issue](https://github.com/PacificBiosciences/pblab/issues) in this
> repository or write to [armin@pacb.com](mailto:armin@pacb.com). PacBio Technical Support and other PacBio staff
> cannot help with pblab, so please do not contact them about it.

Fast tools for PacBio HiFi data, built to work together:

- **pbalign** aligns reads, contigs, and full-length transcripts
- **pbhifiasm** assembles both haplotypes
- **pbdv** calls small variants
- **pbhappy** and **pbtruvari** score calls against truth sets
- **pbcall** calls SNVs, indels and SVs (preview metrics, not part of the release)

[Download](#downloads) release 20261230.

The human numbers are for HG002: PacBio Revio, SPRQ-Nx chemistry, public data, 60 and 90 Gb of HiFi reads, GRCh38.
[Accuracy](docs/accuracy.md) adds HG003, the father of HG002. [pbalign](docs/pbalign.md#other-genomes) adds seven more
species.

pbhifiasm, pbdv, pbhappy and pbtruvari reimplement hifiasm, DeepVariant, hap.py (with RTG Tools vcfeval) and truvari.
pblab is not affiliated with or endorsed by Google, Illumina, Real Time Genomics or the authors of these tools. Their
names only describe what is reimplemented.

## Fastest

Time per genome on one AMD EPYC 9755 CPU (128 cores + SMT, 256 vCPU). pbdv also uses one RTX PRO 6000 GPU.

| Tool                           | Task                        | Status  | 60 Gb        | 90 Gb        |
| ------------------------------ | --------------------------- | ------- | ------------ | ------------ |
| [pbalign](docs/pbalign.md)     | Alignment, unsorted BAM     | preview | **12 s**     | **18 s**     |
|                                | Alignment, sorted BAM + BAI |         | **16 s**     | **24 s**     |
| [pbhifiasm](docs/pbhifiasm.md) | Assembly, both haplotypes   | preview | **1:26 min** | **2:47 min** |
| [pbcall](docs/pbcall.md)       | SNV, indel and SV calling   | preview | **1:19 min** | **1:39 min** |
| [pbdv](docs/pbdv.md)           | Small-variant calling       | preview | **32 s**     | **34 s**     |
| [pbhappy](docs/pbhappy.md)     | Small-variant benchmarking  | preview | **12 s**     | **11 s**     |
| [pbtruvari](docs/pbtruvari.md) | SV benchmarking             | preview | seconds      | seconds      |

## Cheapest

One genome in the cloud, step by step, on AWS EC2 spot instances in us-east-1, 2026-12-31, with this
release and pbcall 26.4.1. Spot prices of that day: m7a.16xlarge $1.3737/h, g6.4xlarge $0.8671/h.

- **Compute cost**: the run of the tool at the spot price of that day. Each tool page also gives the whole instance:
  start, fetch from S3, run, upload to S3.
- **The last three rows** are the assembly route (workflow B): assemble the reads, put the contigs on GRCh38 and lift
  the reads in one pbalign step, then call with pbcall. This route needs no separate alignment. The steps after the
  assembly ran on one instance. The sums leave out the conversion of the contig GFAs to FASTA (one `awk`, 1:11 min).

**60 Gb**

| Step                                | Tool      | Instance          | Time     | Compute cost |
| ----------------------------------- | --------- | ----------------- | -------- | ------------ |
| Align + sort                        | pbalign   | m7a.16xlarge      | 49 s     | $0.019       |
| SNVs, indels, SVs                   | pbcall    | m7a.16xlarge      | 3:00 min | $0.069       |
| Small variants                      | pbdv      | g6.4xlarge (1 L4) | 3:26 min | $0.050       |
| Assembly                            | pbhifiasm | m7a.16xlarge      | 3:48 min | $0.087       |
| Contigs on GRCh38 + lift            | pbalign   | m7a.16xlarge      | 3:14 min | $0.074       |
| SNVs, indels, SVs with the assembly | pbcall    | m7a.16xlarge      | 2:52 min | $0.066       |

**90 Gb**

| Step                                | Tool      | Instance          | Time     | Compute cost |
| ----------------------------------- | --------- | ----------------- | -------- | ------------ |
| Align + sort                        | pbalign   | m7a.16xlarge      | 1:13 min | $0.028       |
| SNVs, indels, SVs                   | pbcall    | m7a.16xlarge      | 3:36 min | $0.083       |
| Small variants                      | pbdv      | g6.4xlarge (1 L4) | 4:15 min | $0.061       |
| Assembly                            | pbhifiasm | m7a.16xlarge      | 7:12 min | $0.165       |
| Contigs on GRCh38 + lift            | pbalign   | m7a.16xlarge      | 6:18 min | $0.144       |
| SNVs, indels, SVs with the assembly | pbcall    | m7a.16xlarge      | 3:32 min | $0.081       |


**Per workflow** (the sum of its steps above; workflows as in [Accuracy](docs/accuracy.md))

| Workflow                               | 60 Gb                | 90 Gb                 |
| -------------------------------------- | -------------------- | --------------------- |
| A: pbalign → pbcall                    | 3:48 min, **$0.087** | 4:50 min, **$0.111**  |
| B: pbhifiasm → contigs + lift → pbcall | 9:54 min, **$0.227** | 17:03 min, **$0.390** |
| C: pbalign → pbdv                      | 4:14 min, **$0.068** | 5:28 min, **$0.089**  |

[Method](docs/method.md).

## Accuracy at a glance

HG002, F1 against GIAB v5.0q. pbcall was trained on this read set, so its numbers are in-sample.

- **A**: pbalign → pbcall
- **B**: pbhifiasm → contigs + lift → pbcall
- **C**: pbalign → pbdv

HG003 and all metrics: [Accuracy](docs/accuracy.md).

**60 Gb**

| Variants | A: pbcall | B: assembly + lift + pbcall | C: pbdv |
| -------- | --------- | --------------------------- | ------- |
| SNP      | 99.788%   | **99.919%**                 | 99.620% |
| INDEL    | 98.471%   | **98.670%**                 | 95.556% |
| SV       | 99.26%    | **99.72%**                  | –       |

**90 Gb**

| Variants | A: pbcall | B: assembly + lift + pbcall | C: pbdv |
| -------- | --------- | --------------------------- | ------- |
| SNP      | 99.826%   | **99.962%**                 | 99.723% |
| INDEL    | 99.167%   | **99.329%**                 | 97.589% |
| SV       | 99.40%    | **99.80%**                  | –       |

## More

- Tools: [pbalign](docs/pbalign.md), [pbhifiasm](docs/pbhifiasm.md), [pbcall](docs/pbcall.md), [pbdv](docs/pbdv.md), [pbhappy](docs/pbhappy.md), [pbtruvari](docs/pbtruvari.md)
- [Accuracy](docs/accuracy.md): all small-variant and SV results
- [Reproduce](docs/reproduce.md): every file, version and command, and the checksums to compare with
- [Method](docs/method.md): hardware, instances, runs
- [Downloads](#downloads): release 20261230

## Downloads

Release [20261230](https://github.com/PacificBiosciences/pblab/releases/tag/20261230) for Linux x86-64: pbalign and
pbhifiasm 26.4.99, and pbdv, pbhappy, pbtruvari and pbsamoa 26.3.99. These builds made the numbers on these pages
([Method](docs/method.md#versions)). pbcall (preview metrics) is not part of it.

It needs glibc 2.17 or newer; pbdv on a GPU also needs an NVIDIA driver. What changed: [CHANGELOG](CHANGELOG.md).

```bash
curl -LO https://github.com/PacificBiosciences/pblab/releases/download/20261230/pblab-20261230-linux-x86_64.tar.xz
echo "1a227d17b0224319a48e750c46eed0ebccd4fa1d23673d556de222bcccb5cd7e  pblab-20261230-linux-x86_64.tar.xz" | sha256sum -c
tar -xJf pblab-20261230-linux-x86_64.tar.xz
export PATH=$PWD/pblab-20261230-linux-x86_64/bin:$PATH
pbalign --version
```

| File                                 | SHA-256                                                            |
| ------------------------------------ | ------------------------------------------------------------------ |
| `pblab-20261230-linux-x86_64.tar.xz` | `1a227d17b0224319a48e750c46eed0ebccd4fa1d23673d556de222bcccb5cd7e` |

Inside: `bin/`, `SHA256SUMS` of the binaries and `README.md` with the commits.

---

License: [Pacific Biosciences Software License Agreement](LICENSE.md).

For Research Use Only. Not for use in diagnostic procedures.
