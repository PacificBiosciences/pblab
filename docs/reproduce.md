# Reproduce

Every number of these pages comes from public data and the commands below. Check each download with its
checksum: the comparisons depend on exact files.

Each block is ready to copy and paste into bash. Run the blocks in order. Each block starts in the folder of
section 1.

## 1. Folders

```text
pblab/
├── bin/                 the pblab tools, aardvark
├── ref/                 GRCh38 (FASTA, .fai), the pbalign indexes
├── truth/
│   ├── giab/            GIAB: v5.0q small variants and SVs of HG002, v4.2.1 small variants of HG003
│   └── strata/          GIAB stratifications v2.0
├── reads/               the two HiFi read files and the read sets made from them
└── runs/<set>/          one folder per read set: alignments, assembly, VCFs
    └── score/{A,B,C}/   the scores of each workflow
```

```bash
mkdir -p pblab && cd pblab
mkdir -p bin ref truth/giab truth/strata reads runs
export PBLAB=$PWD PATH=$PWD/bin:$PATH
```

In a new shell, set the two variables again: `cd pblab && export PBLAB=$PWD PATH=$PWD/bin:$PATH`.

## 2. Software

| Tool                                                  | Version                                         | Where                                                                                                                                                                                                                                               |
| ----------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pbalign, pbhifiasm, pbdv, pbhappy, pbtruvari, pbsamoa | 26.4.99, 26.3.99 ([Method](method.md#versions)) | release [20261230](https://github.com/PacificBiosciences/pblab/releases/tag/20261230): `pblab-20261230-linux-x86_64.tar.xz`, sha256 `1a227d17b0224319a48e750c46eed0ebccd4fa1d23673d556de222bcccb5cd7e`; the commits in [Method](method.md#versions) |
| pbcall                                                | 26.4.1 (4ad02c0)                                | preview metrics, not part of the release; its panel is built in                                                                                                                                                                                     |
| bcftools                                              | 1.23                                            | GitHub release `samtools/bcftools`, built from source (`--write-index` needs 1.18 or newer)                                                                                                                                                         |
| aardvark                                              | v1.2.0                                          | `https://github.com/PacificBiosciences/aardvark/releases/download/v1.2.0/aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz`, sha256 `b6707c8e89214f1d032269ccdf1163eb8a0edd47229696898dfa1ec1aa7c69d0`                                                |
| samtools, bgzip, tabix                                | 1.23                                            | GitHub releases `samtools/samtools` and `samtools/htslib`, built from source; for the data steps and checks                                                                                                                                         |

```bash
cd $PBLAB
# the pblab tools
curl -fLO https://github.com/PacificBiosciences/pblab/releases/download/20261230/pblab-20261230-linux-x86_64.tar.xz
echo "1a227d17b0224319a48e750c46eed0ebccd4fa1d23673d556de222bcccb5cd7e  pblab-20261230-linux-x86_64.tar.xz" | sha256sum -c
tar -xJf pblab-20261230-linux-x86_64.tar.xz -C bin --strip-components=2 pblab-20261230-linux-x86_64/bin
# aardvark
curl -fLO https://github.com/PacificBiosciences/aardvark/releases/download/v1.2.0/aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz
echo "b6707c8e89214f1d032269ccdf1163eb8a0edd47229696898dfa1ec1aa7c69d0  aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz" | sha256sum -c
tar -xzf aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz -C bin --strip-components=1 aardvark-v1.2.0-x86_64-unknown-linux-gnu/aardvark
rm pblab-20261230-linux-x86_64.tar.xz aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz
# samtools, bcftools, bgzip and tabix: their GitHub releases have sources only; the build needs gcc, make and zlib
mkdir -p src && cd src
for t in htslib samtools bcftools; do curl -fLO https://github.com/samtools/$t/releases/download/1.23/$t-1.23.tar.bz2; done
sha256sum -c <<'EOF'
63927199ef9cea03096345b95d96cb600ae10385248b2ef670b0496c2ab7e4cd  htslib-1.23.tar.bz2
f228db57d25b724ea26fe55c1c91529f084ef564888865fb190dd87bd04ee74c  samtools-1.23.tar.bz2
5acde0ac38f7981da1b89d8851a1a425d1c275e1eb76581925c04ca4252c0778  bcftools-1.23.tar.bz2
EOF
for t in htslib samtools bcftools; do tar -xjf $t-1.23.tar.bz2; done
(cd htslib-1.23 && ./configure --disable-bz2 --disable-lzma --disable-libcurl && make -j 16)
(cd samtools-1.23 && ./configure --with-htslib=../htslib-1.23 --without-curses && make -j 16)
(cd bcftools-1.23 && ./configure --with-htslib=../htslib-1.23 && make -j 16)
cp htslib-1.23/bgzip htslib-1.23/tabix samtools-1.23/samtools bcftools-1.23/bcftools ../bin/
cd .. && rm -rf src
```

pbcall is a preview and not part of the release: put `pbcall` into `bin/`. Its panel is built in.

## 3. Data

| File                      | Where                                                                                                                                                                                                                                                                                                             | Checksum                                                                                                                                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HG002 HiFi reads          | `https://downloads.pacbcloud.com/public/2026Q2/HG002-SPRQ-Nx/Use1/hifi_reads/m84031_260504_231011_s1.hifi_reads.bc2002.bam`                                                                                                                                                                                       | md5 `0a4a60c45f1409872a6351a14354ca75` (8,907,432 reads, 144,621,006,554 bases)                                                                                                                     |
| HG002 read index          | same URL + `.pbi`                                                                                                                                                                                                                                                                                                 | md5 `f901a5b5d5e12ddc72c0d4ccc1db4bea`                                                                                                                                                              |
| GRCh38                    | `https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz`                                                                                                                                       | md5 `a08035b6a6e31780e96a34008ff21bd6`                                                                                                                                                              |
| HG003 HiFi reads          | `https://downloads.pacbcloud.com/public/revio/2024Q4/WGS/GIAB_trio/HG003/m84039_241002_000337_s3.hifi_reads.bc2020.bam`                                                                                                                                                                                           | md5 `f53c07efc4d95449ec003fadf3527dd7` (7,790,978 reads, 109,773,789,328 bases)                                                                                                                     |
| HG003 read index          | same URL + `.pbi`                                                                                                                                                                                                                                                                                                 | md5 `bf09ef672e09c1c893f02894c5ef5a8e`                                                                                                                                                              |
| HG003 GIAB small variants | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG003_NA24149_father/NISTv4.2.1/GRCh38/`: `HG003_GRCh38_1_22_v4.2.1_benchmark.vcf.gz` (+ `.tbi`), `HG003_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed`                                                                        | VCF md5 `ea98d8b9de762e050e34666462bf3452`; BED md5 `26f7a0a353c653e4e2979654586110b1`                                                                                                              |
| GIAB stratifications v2.0 | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/genome-stratifications/v2.0/GRCh38/`: `v2.0-GRCh38-stratifications.tsv` and the 127 BEDs it lists, in their subdirectories                                                                                                                      | TSV md5 `d698d9333c74207ac141ff272679d402`                                                                                                                                                          |
| HG002 GIAB v5.0q          | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/v5.0q/`: `HG002_GRCh38_v5.0q_smvar.vcf.gz` (+ `.tbi`), `HG002_GRCh38_v5.0q_smvar.benchmark.bed` (small variants), `HG002_GRCh38_v5.0q_stvar.vcf.gz` (+ `.tbi`), `HG002_GRCh38_v5.0q_stvar.benchmark.bed` (SVs) | small variants: VCF md5 `c71acc71069bf7cd7f51eb8fb0c1a1ab`; BED md5 `3366858af85875cbb3c579412ffa4c56`; SVs: VCF md5 `34dbeeac5eb3fc09e94c5cb8cfe9e24f`; BED md5 `55fc11c80ff376c0a8da99d0c69004f3` |

Download all files (about 125 GB; the two read files are 71 and 51 GB). A file that is already there is not
downloaded again:

```bash
cd $PBLAB
get() { [ -s "$2" ] || { curl -fL --create-dirs -o "$2.part" "$1" && mv "$2.part" "$2"; }; }
P=https://downloads.pacbcloud.com/public
G=https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab
for f in $P/2026Q2/HG002-SPRQ-Nx/Use1/hifi_reads/m84031_260504_231011_s1.hifi_reads.bc2002.bam \
         $P/revio/2024Q4/WGS/GIAB_trio/HG003/m84039_241002_000337_s3.hifi_reads.bc2020.bam; do
    get $f reads/$(basename $f); get $f.pbi reads/$(basename $f).pbi
done
get https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz \
    ref/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz
for f in HG003_GRCh38_1_22_v4.2.1_benchmark.vcf.gz HG003_GRCh38_1_22_v4.2.1_benchmark.vcf.gz.tbi \
         HG003_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed; do
    get $G/release/AshkenazimTrio/HG003_NA24149_father/NISTv4.2.1/GRCh38/$f truth/giab/$f
done
for f in smvar.vcf.gz smvar.vcf.gz.tbi smvar.benchmark.bed stvar.vcf.gz stvar.vcf.gz.tbi stvar.benchmark.bed; do
    get $G/release/AshkenazimTrio/HG002_NA24385_son/v5.0q/HG002_GRCh38_v5.0q_$f truth/giab/HG002_GRCh38_v5.0q_$f
done
# the stratifications: the TSV and the files of the GIAB md5 list (checked here)
S=$G/release/genome-stratifications/v2.0
get $S/GRCh38/v2.0-GRCh38-stratifications.tsv truth/strata/GRCh38/v2.0-GRCh38-stratifications.tsv
get $S/b38.md5 truth/strata/b38.md5
(cd truth/strata && while read -r _ f; do get $S/$f $f; done < b38.md5 && md5sum -c --quiet b38.md5)
```

Check the downloads (the two read files take a few minutes):

```bash
cd $PBLAB
md5sum -c <<'EOF'
0a4a60c45f1409872a6351a14354ca75  reads/m84031_260504_231011_s1.hifi_reads.bc2002.bam
f901a5b5d5e12ddc72c0d4ccc1db4bea  reads/m84031_260504_231011_s1.hifi_reads.bc2002.bam.pbi
f53c07efc4d95449ec003fadf3527dd7  reads/m84039_241002_000337_s3.hifi_reads.bc2020.bam
bf09ef672e09c1c893f02894c5ef5a8e  reads/m84039_241002_000337_s3.hifi_reads.bc2020.bam.pbi
a08035b6a6e31780e96a34008ff21bd6  ref/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz
ea98d8b9de762e050e34666462bf3452  truth/giab/HG003_GRCh38_1_22_v4.2.1_benchmark.vcf.gz
26f7a0a353c653e4e2979654586110b1  truth/giab/HG003_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed
c71acc71069bf7cd7f51eb8fb0c1a1ab  truth/giab/HG002_GRCh38_v5.0q_smvar.vcf.gz
3366858af85875cbb3c579412ffa4c56  truth/giab/HG002_GRCh38_v5.0q_smvar.benchmark.bed
34dbeeac5eb3fc09e94c5cb8cfe9e24f  truth/giab/HG002_GRCh38_v5.0q_stvar.vcf.gz
55fc11c80ff376c0a8da99d0c69004f3  truth/giab/HG002_GRCh38_v5.0q_stvar.benchmark.bed
d698d9333c74207ac141ff272679d402  truth/strata/GRCh38/v2.0-GRCh38-stratifications.tsv
EOF
```

Prepare the reference and the BEDs:

```bash
cd $PBLAB
REF=ref/human_GRCh38_no_alt_analysis_set.fasta
zcat ref/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz > $REF
samtools faidx $REF
pbalign index -j 256 $REF ref/GRCh38.pai                            # for A and C
pbalign index -j 256 --preset CONTIG $REF ref/GRCh38.contig.pai     # for B
for b in truth/giab/*.bed; do bgzip -f $b && tabix -p bed $b.gz; done
```

## 4. Read sets

pbsamoa keeps random ZMWs until their bases reach the target. Without `--seed`, it derives the seed from the header of
the input, as samtools 1.24 and later do. So the same file always gives the same reads; for the HG002 file the seed is
2664284907. The `.pbi` must be next to the BAM.

```bash
cd $PBLAB
for y in 60G 90G; do
    pbsamoa subsample --yield $y reads/m84031_260504_231011_s1.hifi_reads.bc2002.bam reads/hg002.$y.reads.bam
    pbsamoa subsample --yield $y reads/m84039_241002_000337_s3.hifi_reads.bc2020.bam reads/hg003.$y.reads.bam
done
```

| Set       | Reads     | Bases          | Records (see [Check your results](#check-your-results)) |
| --------- | --------- | -------------- | ------------------------------------------------------- |
| hg002.60G | 3,695,102 | 60,000,011,335 | `13cbe0e62e5d3ad87b59121241bf666b`                      |
| hg002.90G | 5,542,653 | 90,000,006,862 | `0f5f2c935447606145df3158027961fc`                      |
| hg003.60G | 4,257,643 | 60,000,013,949 | `55805c5ebc7507ccf3e64df9a5cab75e`                      |
| hg003.90G | 6,387,170 | 90,000,005,879 | `0e61c87330a4534748f159318007f3c8`                      |

## 5. Pipeline

For one read set: set `SET` to `hg002.60G`, `hg002.90G`, `hg003.60G` or `hg003.90G`.

```bash
SET=hg002.90G
cd $PBLAB && mkdir -p runs/$SET && cd runs/$SET
REF=$PBLAB/ref/human_GRCh38_no_alt_analysis_set.fasta
READS=$PBLAB/reads/$SET.reads.bam

# A: pbalign -> pbcall
pbalign align -j 256 --sort $PBLAB/ref/GRCh38.pai $READS aligned.bam                   # without --sort: unsorted; aligned.cram: CRAM
pbcall -j 256 --haploid-xy $REF aligned.bam A.vcf.gz  # SNVs, indels, SVs

# B: pbhifiasm -> contigs + lift -> pbcall
pbhifiasm -j 256 -o asm $READS                                                         # asm.bp.hap{1,2}.p_ctg.gfa
for h in hap1 hap2; do
    awk -F'\t' '$1 == "S" {print ">"$2; print $3}' asm.bp.$h.p_ctg.gfa > $h.fa
    pbalign align -j 256 --preset CONTIG --sort $PBLAB/ref/GRCh38.contig.pai $h.fa $h.bam
done
cat hap1.fa hap2.fa > contigs.fa
pbalign index -j 256 contigs.fa contigs.pai
pbalign align -j 256 --sort --assembly-index contigs.pai --assembly-bam hap1.bam,hap2.bam $PBLAB/ref/GRCh38.pai \
    $READS lifted.bam
pbcall -j 256 --haploid-xy --asm-bam hap1.bam,hap2.bam $REF lifted.bam B.vcf.gz

# C: pbalign -> pbdv
pbdv run --device gpu --gpu-id 0 -j 128 --ref $REF --output-vcf C.vcf --output-gvcf C.g.vcf aligned.bam
```

Threads as in [Method](method.md). For Cheapest:

- one thread per vCPU: `-j 64` on m7a.16xlarge, `-j 16` for pbdv on g6.4xlarge (L4);
- pbalign with `--max-memory 64G` for the contigs and the lift.

## 6. Scoring

For the read set of section 5 (set `SET` again in a new shell). HG002 is scored against GIAB v5.0q (small variants and
SVs), HG003 against GIAB v4.2.1 (small variants only). pbtruvari scores the SVs of A and B; pbdv (C) calls no SVs.

```bash
SET=hg002.90G
cd $PBLAB/runs/$SET
REF=$PBLAB/ref/human_GRCh38_no_alt_analysis_set.fasta
STRATA=$PBLAB/truth/strata/GRCh38/v2.0-GRCh38-stratifications.tsv
SM=$PBLAB/truth/giab/HG002_GRCh38_v5.0q_smvar
SV=$PBLAB/truth/giab/HG002_GRCh38_v5.0q_stvar
V421=$PBLAB/truth/giab/HG003_GRCh38_1_22_v4.2.1_benchmark
for X in A B C; do
    mkdir -p score/$X && cd score/$X
    # q.vcf.gz: pbcall writes chrX and chrY outside the PARs haploid (--haploid-xy); write them as homozygous
    # (as hap.py expects). pbdv writes them diploid.
    if [ $X = C ]; then
        bgzip -c ../../C.vcf > q.vcf.gz
    else
        zcat ../../$X.vcf.gz | awk 'BEGIN{FS=OFS="\t"} /^#/ {print; next}
            ($1=="chrX"||$1=="chrY") {split($9,f,":"); for(i=1;i<=length(f);i++) if(f[i]=="GT"){n=split($10,v,":");
                if(v[i]!~/[\/|]/) v[i]=v[i]"/"v[i]; s=v[1]; for(j=2;j<=n;j++) s=s":"v[j]; $10=s}} {print}' \
            | bgzip > q.vcf.gz
    fi
    tabix -f -p vcf q.vcf.gz
    # aq.vcf.gz for aardvark: PASS, no symbolic alleles, no genotype of three alleles, biallelic
    bcftools view -f PASS -e 'ALT~"<" || FMT/GT~"[|/].*[|/]"' q.vcf.gz | bcftools norm -m -any \
        | bcftools annotate -x INFO/SVTYPE,INFO/SVLEN,INFO/END -Oz --write-index=tbi -o aq.vcf.gz

    if [[ $SET == hg003.* ]]; then
        # GIAB v4.2.1 -> v421.summary.csv (all regions, rows SNP/INDEL PASS), small_v421/summary.tsv;
        # outside segmental duplications: v421.extended.csv, Subset GRCh38_notinsegdups.bed.gz
        pbhappy $V421.vcf.gz q.vcf.gz --pass-only -r $REF -f ${V421}_noinconsistent.bed.gz --stratification $STRATA \
            --engine=vcfeval --threads 256 -o v421
        aardvark compare --preset small -r $REF -t $V421.vcf.gz -b ${V421}_noinconsistent.bed.gz -q aq.vcf.gz -o small_v421
    else
        # small variants, GIAB v5.0q -> v50q.summary.csv, small/summary.tsv; all variants -> full/summary.tsv
        pbhappy $SM.vcf.gz q.vcf.gz --pass-only -r $REF -f $SM.benchmark.bed.gz --stratification $STRATA \
            --engine=vcfeval --star-as-ref --gender male --threads 256 -o v50q
        aardvark compare --preset small -r $REF -t $SM.vcf.gz -b $SM.benchmark.bed.gz -q aq.vcf.gz -o small
        aardvark compare --preset large -r $REF -t $SV.vcf.gz -b $SV.benchmark.bed.gz -q aq.vcf.gz -o full
        # SVs, GIAB v5.0q -> tv/refine.variant_summary.json; truvari 4.2.2 gives the same records
        if [ $X != C ]; then
            bcftools norm -m-any -Oz --write-index=tbi -o split.vcf.gz ../../$X.vcf.gz
            pbtruvari bench --reference $REF --includebed $SV.benchmark.bed.gz --base $SV.vcf.gz --comp split.vcf.gz \
                --output tv --passonly --pick ac --dup-to-ins -j 64
            pbtruvari refine --reference $REF --regions tv/candidate.refine.bed --recount --use-region-coords \
                --use-original-vcfs --threads 64 --align mafft --mafft-timeout 60 tv
        fi
    fi
    cd ../..
done
```

aardvark reports in `summary.tsv`, rows GT and BASEPAIR of ALL, ALL, ALL.

## Check your results

| Check                                  | 60 Gb                              | 90 Gb                              |
| -------------------------------------- | ---------------------------------- | ---------------------------------- |
| HG002 read set records (command below) | `13cbe0e62e5d3ad87b59121241bf666b` | `0f5f2c935447606145df3158027961fc` |
| HG003 read set records                 | `55805c5ebc7507ccf3e64df9a5cab75e` | `0e61c87330a4534748f159318007f3c8` |
| HG002 aligned BAM records, sorted      | `8db327d5f11cf4da70fa7058d865f406` | `84caf0ff475d8fe4ff567231d426863c` |
| HG002 pbcall VCF records (A)           | `abc3b0ebff2148f6a836891a683a8cbd` | `db0a1786277c24f56f34a4181f254048` |
| HG002 pbcall VCF records (B)           | `4f1b66ecc229c6f3cce60cded93593fe` | `11e7843c9f9451c51f61603ce252de05` |
| HG002 pbdv VCF records (RTX PRO 6000)  | `2b77c1ecd56738a7cdeef2a3dec54edf` | `ff305aadaa122b07693cb1bf3b5d1283` |
| HG002 contigs `hap1.fa` md5            | `5299cd3bef1c3f4e37c1e74d2189ce47` | `48e12f68ea5e32658237bec2fe16fce9` |
| HG002 contigs `hap2.fa` md5            | `31f1908aa8ec9d1a8c4a1f9adf2a91cd` | `8e5e07ee54eff4952fc0ac7cc27bff88` |

```bash
SET=hg002.90G
cd $PBLAB
samtools view reads/$SET.reads.bam | md5sum                       # read set records, without the header
cd runs/$SET
samtools view aligned.bam | md5sum                                # aligned records
for X in A B; do zcat $X.vcf.gz | grep -v '^#' | md5sum; done     # pbcall VCF records
grep -v '^#' C.vcf | md5sum                                       # pbdv VCF records
md5sum hap1.fa hap2.fa                                            # contigs
```

File md5s depend on the header (command lines, paths), so compare records. pbdv on another GPU model can differ in the
last bits of floating point ([pbdv](pbdv.md)).

[Back to the overview](../README.md)
