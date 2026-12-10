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

[Download](#downloads) release 20261210.

The human numbers are for HG002: PacBio Revio, SPRQ-Nx chemistry, public data, 60 and 90 Gb of HiFi reads, GRCh38.
[Accuracy](docs/accuracy.md) adds HG003, the father of HG002. [pbalign](docs/pbalign.md#other-genomes) adds seven more
species.

pbhifiasm, pbdv, pbhappy and pbtruvari reimplement hifiasm, DeepVariant, hap.py (with RTG Tools vcfeval) and truvari.
pblab is not affiliated with or endorsed by Google, Illumina, Real Time Genomics or the authors of these tools. Their
names only describe what is reimplemented.

## Fastest

Time per genome on one AMD EPYC 9755 CPU (128 cores + SMT, 256 vCPU). pbdv also uses one RTX PRO 6000 GPU.

| Tool                           | Task                        | Status       | 60 Gb        | 90 Gb        |
| ------------------------------ | --------------------------- | ------------ | ------------ | ------------ |
| [pbalign](docs/pbalign.md)     | Alignment, unsorted BAM     | preview      | **18 s**     | **27 s**     |
|                                | Alignment, sorted BAM + BAI |              | **25 s**     | **37 s**     |
| [pbhifiasm](docs/pbhifiasm.md) | Assembly, both haplotypes   | preview      | **1:25 min** | **2:39 min** |
| [pbcall](docs/pbcall.md)       | SNV, indel and SV calling   | preview      | **1:23 min** | **1:34 min** |
| [pbdv](docs/pbdv.md)           | Small-variant calling       | preview      | **32 s**     | **36 s**     |
| [pbhappy](docs/pbhappy.md)     | Small-variant benchmarking  | preview      | **14 s**     | **14 s**     |
| [pbtruvari](docs/pbtruvari.md) | SV benchmarking             | preview      | **24 s**     | **27 s**     |

## Cheapest

One genome in the cloud, step by step, on AWS EC2 spot instances in us-east-1 (2026-12-11; pbalign HiFi: 2026-12-03; pbhifiasm and pbdv:
2026-11-30).

- **Compute cost**: the run of the tool at the spot price of that day. Each tool page also gives the whole instance:
  start, fetch from S3, run, upload to S3.
- **The last three rows** are the assembly route (workflow B): assemble the reads, put the contigs on GRCh38 and lift
  the reads in one pbalign step, then call with pbcall. This route needs no separate alignment. The steps after the
  assembly ran on one instance.

**60 Gb**

| Step                                | Tool      | Instance          | Time     | Compute cost |
| ----------------------------------- | --------- | ----------------- | -------- | ------------ |
| Align + sort                        | pbalign   | m7a.16xlarge      | 50 s     | $0.014       |
| SNVs, indels, SVs                   | pbcall    | m7a.16xlarge      | 4:03 min | $0.075       |
| Small variants                      | pbdv      | g6.4xlarge (1 L4) | 3:39 min | $0.060       |
| Assembly                            | pbhifiasm | m7a.16xlarge      | 3:56 min | $0.057       |
| Contigs on GRCh38 + lift            | pbalign   | m7a.16xlarge      | 4:02 min | $0.075       |
| SNVs, indels, SVs with the assembly | pbcall    | m7a.16xlarge      | 4:17 min | $0.079       |

**90 Gb**

| Step                                | Tool      | Instance          | Time      | Compute cost |
| ----------------------------------- | --------- | ----------------- | --------- | ------------ |
| Align + sort                        | pbalign   | m7a.16xlarge      | 1:17 min  | $0.022       |
| SNVs, indels, SVs                   | pbcall    | m7a.16xlarge      | 4:33 min  | $0.083       |
| Small variants                      | pbdv      | g6.4xlarge (1 L4) | 4:27 min  | $0.077       |
| Assembly                            | pbhifiasm | m7a.16xlarge      | 7:54 min  | $0.114       |
| Contigs on GRCh38 + lift            | pbalign   | m7a.16xlarge      | 7:27 min  | $0.138       |
| SNVs, indels, SVs with the assembly | pbcall    | m7a.16xlarge      | 4:33 min  | $0.084       |


**Per workflow** (the sum of its steps above; workflows as in [Accuracy](docs/accuracy.md))

| Workflow                               | 60 Gb                 | 90 Gb                 |
| -------------------------------------- | --------------------- | --------------------- |
| A: pbalign → pbcall                    | 4:53 min, **$0.089**  | 5:50 min, **$0.105**  |
| B: pbhifiasm → contigs + lift → pbcall | 12:15 min, **$0.211** | 19:54 min, **$0.336** |
| C: pbalign → pbdv                      | 4:29 min, **$0.074**  | 5:44 min, **$0.099**  |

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
| SNP      | 99.750%   | **99.861%**                 | 99.616% |
| INDEL    | 98.335%   | **98.485%**                 | 95.549% |
| SV       | 99.38%    | **99.59%**                  | –       |

**90 Gb**

| Variants | A: pbcall | B: assembly + lift + pbcall | C: pbdv |
| -------- | --------- | --------------------------- | ------- |
| SNP      | 99.823%   | **99.923%**                 | 99.717% |
| INDEL    | 99.064%   | **99.192%**                 | 97.582% |
| SV       | 99.51%    | **99.71%**                  | –       |

## More

- Tools: [pbalign](docs/pbalign.md), [pbhifiasm](docs/pbhifiasm.md), [pbcall](docs/pbcall.md), [pbdv](docs/pbdv.md), [pbhappy](docs/pbhappy.md), [pbtruvari](docs/pbtruvari.md)
- [Accuracy](docs/accuracy.md): all small-variant and SV results
- [Reproduce](docs/reproduce.md): every file, version and command, and the checksums to compare with
- [Method](docs/method.md): hardware, instances, runs
- [Downloads](#downloads): release 20261210

## Downloads

Release [20261210](https://github.com/PacificBiosciences/pblab/releases/tag/20261210) for Linux x86-64: pbalign,
pbhifiasm, pbdv, pbhappy, pbtruvari and pbsamoa 26.3.99. These are the builds that made the numbers on these pages
([Method](docs/method.md#versions)). pbcall (preview metrics) is not part of it.

It needs glibc 2.17 or newer; pbdv on a GPU also needs an NVIDIA driver. What changed: [CHANGELOG](CHANGELOG.md).

```bash
curl -LO https://github.com/PacificBiosciences/pblab/releases/download/20261210/pblab-20261210-linux-x86_64.tar.xz
echo "e1656cf425afc87fa10609f7485d13553cf599f6b584e96cfa97f7a779c9d623  pblab-20261210-linux-x86_64.tar.xz" | sha256sum -c
tar -xJf pblab-20261210-linux-x86_64.tar.xz
export PATH=$PWD/pblab-20261210-linux-x86_64/bin:$PATH
pbalign --version
```

| File                                  | SHA-256                                                            |
| ------------------------------------- | ------------------------------------------------------------------ |
| `pblab-20261210-linux-x86_64.tar.xz`  | `e1656cf425afc87fa10609f7485d13553cf599f6b584e96cfa97f7a779c9d623` |

Inside: `bin/`, `SHA256SUMS` of the binaries and `README.md` with the commits.

---

For Research Use Only. Not for use in diagnostic procedures.
