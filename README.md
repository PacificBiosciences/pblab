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

- **pbalign** aligns reads and contigs
- **pbhifiasm** assembles both haplotypes
- **pbdv** calls small variants
- **pbhappy** and **pbtruvari** score calls against truth sets
- **pbcall** calls SNVs, indels and SVs (preview metrics, not part of the release)

[Download](#downloads) release 20261130b.

The human numbers are for HG002: PacBio Revio, SPRQ-Nx chemistry, public data, 60 and 90 Gb of HiFi reads, GRCh38.
[Accuracy](docs/accuracy.md) adds HG003, the father of HG002. [pbalign](docs/pbalign.md#other-genomes) adds seven more
species.

pbhifiasm, pbdv, pbhappy and pbtruvari reimplement hifiasm, DeepVariant, hap.py (with RTG Tools vcfeval) and truvari.
pblab is not affiliated with or endorsed by Google, Illumina, Real Time Genomics or the authors of these tools. Their
names only describe what is reimplemented.

## Fastest

Time per genome on one AMD EPYC 9755 CPU (128 cores + SMT, 256 vCPU). pbcall and pbdv also use one RTX PRO 6000 GPU.

| Tool                           | Task                        | Status       | 60 Gb        | 90 Gb        |
| ------------------------------ | --------------------------- | ------------ | ------------ | ------------ |
| [pbalign](docs/pbalign.md)     | Alignment, unsorted BAM     | preview      | **21 s**     | **32 s**     |
|                                | Alignment, sorted BAM + BAI |              | **27 s**     | **40 s**     |
| [pbhifiasm](docs/pbhifiasm.md) | Assembly, both haplotypes   | preview      | **1:26 min** | **2:42 min** |
| [pbcall](docs/pbcall.md)       | SNV, indel and SV calling   | preview      | **1:22 min** | **1:22 min** |
| [pbdv](docs/pbdv.md)           | Small-variant calling       | preview      | **29 s**     | **33 s**     |
| [pbhappy](docs/pbhappy.md)     | Small-variant benchmarking  | preview      | **12 s**     | **14 s**     |
| [pbtruvari](docs/pbtruvari.md) | SV benchmarking             | preview      | **23 s**     | **16 s**     |

## Cheapest

One genome in the cloud, step by step, on AWS EC2 spot instances in us-east-1 (2026-11-30; pbalign align + sort:
2026-11-25).

- **Compute cost**: the run of the tool at the spot price of that day. Each tool page also gives the whole instance:
  start, fetch from S3, run, upload to S3.
- **The last three rows** are the assembly route (workflow B): assemble the reads, put the contigs on GRCh38 and lift
  the reads in one pbalign step, then call with pbcall. This route needs no separate alignment. The steps after the
  assembly ran on one instance.

**60 Gb**

| Step                                | Tool      | Instance          | Time     | Compute cost |
| ----------------------------------- | --------- | ----------------- | -------- | ------------ |
| Align + sort                        | pbalign   | m7a.16xlarge      | 59 s     | $0.015       |
| SNVs, indels, SVs                   | pbcall    | m7a.16xlarge      | 5:38 min | $0.081       |
| Small variants                      | pbdv      | g6.4xlarge (1 L4) | 3:39 min | $0.060       |
| Assembly                            | pbhifiasm | m7a.16xlarge      | 3:56 min | $0.057       |
| Contigs on GRCh38 + lift            | pbalign   | m7a.16xlarge      | 5:43 min | $0.083       |
| SNVs, indels, SVs with the assembly | pbcall    | m7a.16xlarge      | 6:10 min | $0.089       |

**90 Gb**

| Step                                | Tool      | Instance          | Time      | Compute cost |
| ----------------------------------- | --------- | ----------------- | --------- | ------------ |
| Align + sort                        | pbalign   | m7a.16xlarge      | 1:28 min  | $0.023       |
| SNVs, indels, SVs                   | pbcall    | m7a.16xlarge      | 6:40 min  | $0.096       |
| Small variants                      | pbdv      | g6.4xlarge (1 L4) | 4:27 min  | $0.077       |
| Assembly                            | pbhifiasm | m7a.16xlarge      | 7:54 min  | $0.114       |
| Contigs on GRCh38 + lift            | pbalign   | m7a.16xlarge      | 9:25 min  | $0.136       |
| SNVs, indels, SVs with the assembly | pbcall    | m7a.16xlarge      | 6:50 min  | $0.099       |


**Per workflow** (the sum of its steps above; workflows as in [Accuracy](docs/accuracy.md))

| Workflow                               | 60 Gb                 | 90 Gb                 |
| -------------------------------------- | --------------------- | --------------------- |
| A: pbalign → pbcall                    | 6:37 min, **$0.096**  | 8:08 min, **$0.119**  |
| B: pbhifiasm → contigs + lift → pbcall | 15:49 min, **$0.229** | 24:09 min, **$0.349** |
| C: pbalign → pbdv                      | 4:38 min, **$0.075**  | 5:55 min, **$0.100**  |

[Method](docs/method.md).

## Accuracy at a glance

HG002, F1 against the T2T-Q100 v1.1 truth. pbcall was trained on this read set, so its numbers are in-sample.

- **A**: pbalign → pbcall
- **B**: pbhifiasm → contigs + lift → pbcall
- **C**: pbalign → pbdv

More truths, HG003 and all metrics: [Accuracy](docs/accuracy.md).

**60 Gb**

| Variants | A: pbcall | B: assembly + lift + pbcall | C: pbdv |
| -------- | --------- | --------------------------- | ------- |
| SNP      | 99.738%   | **99.858%**                 | 99.616% |
| INDEL    | 98.261%   | **98.411%**                 | 95.550% |
| SV       | 99.21%    | **99.59%**                  | –       |

**90 Gb**

| Variants | A: pbcall | B: assembly + lift + pbcall | C: pbdv |
| -------- | --------- | --------------------------- | ------- |
| SNP      | 99.816%   | **99.921%**                 | 99.717% |
| INDEL    | 99.006%   | **99.130%**                 | 97.582% |
| SV       | 99.40%    | **99.71%**                  | –       |

## More

- Tools: [pbalign](docs/pbalign.md), [pbhifiasm](docs/pbhifiasm.md), [pbcall](docs/pbcall.md), [pbdv](docs/pbdv.md), [pbhappy](docs/pbhappy.md), [pbtruvari](docs/pbtruvari.md)
- [Accuracy](docs/accuracy.md): all small-variant and SV results
- [Reproduce](docs/reproduce.md): every file, version and command, and the checksums to compare with
- [Method](docs/method.md): hardware, instances, runs
- [Downloads](#downloads): release 20261130b

## Downloads

Release [20261130b](https://github.com/PacificBiosciences/pblab/releases/tag/20261130b) for Linux x86-64: pbalign,
pbhifiasm, pbdv, pbhappy, pbtruvari and pbsamoa 26.3.99. These are the builds that made the numbers on these pages
([Method](docs/method.md#versions)). pbcall (preview metrics) is not part of it.

It needs glibc 2.17 or newer; pbdv on a GPU also needs an NVIDIA driver. What changed: [CHANGELOG](CHANGELOG.md).

```bash
curl -LO https://github.com/PacificBiosciences/pblab/releases/download/20261130b/pblab-20261130b-linux-x86_64.tar.xz
echo "8c7a4fb805e42c50508574984547e3bdc5b85632cd62f137b7816f1b484621a4  pblab-20261130b-linux-x86_64.tar.xz" | sha256sum -c
tar -xJf pblab-20261130b-linux-x86_64.tar.xz
export PATH=$PWD/pblab-20261130b-linux-x86_64/bin:$PATH
pbalign --version
```

| File                                  | SHA-256                                                            |
| ------------------------------------- | ------------------------------------------------------------------ |
| `pblab-20261130b-linux-x86_64.tar.xz` | `8c7a4fb805e42c50508574984547e3bdc5b85632cd62f137b7816f1b484621a4` |

Inside: `bin/`, `SHA256SUMS` of the binaries and `README.md` with the commits.

Earlier releases, with older builds than those of these pages:

- [20261130](https://github.com/PacificBiosciences/pblab/releases/tag/20261130)
- [20261126b](https://github.com/PacificBiosciences/pblab/releases/tag/20261126b)
- [20261021](https://github.com/PacificBiosciences/pblab/releases/tag/20261021): pbweave, pbdv, pbhappy, pbtruvari,
  pbsamoa; BSD-3-Clause-Clear

---

For Research Use Only. Not for use in diagnostic procedures.
