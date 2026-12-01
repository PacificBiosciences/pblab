# Reproduce

Every number of these pages comes from public data and the commands below. Check each download with its
checksum: the comparisons depend on exact files.

Each block is ready to copy and paste into bash. Run the blocks in order. Each block starts in the folder of
section 1.

## 1. Folders

```text
pblab/
├── bin/                 the pblab tools, aardvark
├── ref/                 GRCh38 (FASTA, .fai), the pbalign indexes, pbcall.panel
├── truth/
│   ├── giab/            GIAB v4.2.1 small variants of HG002 and HG003
│   ├── q100/            T2T-Q100 small variants and SVs of HG002
│   └── strata/          GIAB stratifications v2.0
├── reads/               the two HiFi read files and the read sets made from them
└── runs/<set>/          one folder per read set: alignments, assembly, VCFs
    └── score/{A,B,C}/   the scores of each workflow
```

```bash
mkdir -p pblab && cd pblab
mkdir -p bin ref truth/giab truth/q100 truth/strata reads runs
export PBLAB=$PWD PATH=$PWD/bin:$PATH
```

In a new shell, set the two variables again: `cd pblab && export PBLAB=$PWD PATH=$PWD/bin:$PATH`.

## 2. Software

| Tool                                                  | Version           | Where                                                                                                                                                                                                                                                  |
| ----------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| pbalign, pbhifiasm, pbdv, pbhappy, pbtruvari, pbsamoa | 26.3.99           | release [20261201b](https://github.com/PacificBiosciences/pblab/releases/tag/20261201b): `pblab-20261201b-linux-x86_64.tar.xz`, sha256 `011814d2e20ae4a1f961db5738bc1a91b706c9d75b5ed950ba86f5b5ef06671d`; the commits in [Method](method.md#versions) |
| pbcall                                                | 26.3.99 (343a246) | preview metrics, not part of the release; with its panel `pbcall.panel`                                                                                                                                                                                |
| bcftools                                              | 1.23              | GitHub release `samtools/bcftools`, built from source (`--write-index` needs 1.18 or newer)                                                                                                                                                            |
| bedtools                                              | v2.31.0           | GitHub release `arq5x/bedtools2`: `bedtools.static`; for the A-or-B-only check                                                                                                                                                                         |
| aardvark                                              | v1.2.0            | `https://github.com/PacificBiosciences/aardvark/releases/download/v1.2.0/aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz`, sha256 `b6707c8e89214f1d032269ccdf1163eb8a0edd47229696898dfa1ec1aa7c69d0`                                                   |
| samtools, bgzip, tabix                                | 1.23              | GitHub releases `samtools/samtools` and `samtools/htslib`, built from source; for the data steps and checks                                                                                                                                            |

```bash
cd $PBLAB
# the pblab tools
curl -fLO https://github.com/PacificBiosciences/pblab/releases/download/20261201b/pblab-20261201b-linux-x86_64.tar.xz
echo "011814d2e20ae4a1f961db5738bc1a91b706c9d75b5ed950ba86f5b5ef06671d  pblab-20261201b-linux-x86_64.tar.xz" | sha256sum -c
tar -xJf pblab-20261201b-linux-x86_64.tar.xz -C bin --strip-components=2 pblab-20261201b-linux-x86_64/bin
# aardvark
curl -fLO https://github.com/PacificBiosciences/aardvark/releases/download/v1.2.0/aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz
echo "b6707c8e89214f1d032269ccdf1163eb8a0edd47229696898dfa1ec1aa7c69d0  aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz" | sha256sum -c
tar -xzf aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz -C bin --strip-components=1 aardvark-v1.2.0-x86_64-unknown-linux-gnu/aardvark
rm pblab-20261201b-linux-x86_64.tar.xz aardvark-v1.2.0-x86_64-unknown-linux-gnu.tar.gz
# bedtools: the static binary of its GitHub release
curl -fL -o bin/bedtools https://github.com/arq5x/bedtools2/releases/download/v2.31.0/bedtools.static
echo "3f9fad3cc3cf48d3471b272c0ef5525db14f00790ed938e933ce3cf6f9111623  bin/bedtools" | sha256sum -c && chmod +x bin/bedtools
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

pbcall is a preview and not part of the release: put `pbcall` into `bin/` and `pbcall.panel` into `ref/`.

## 3. Data

| File                      | Where                                                                                                                                                                                                                                       | Checksum                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| HG002 HiFi reads          | `https://downloads.pacbcloud.com/public/2026Q2/HG002-SPRQ-Nx/Use1/hifi_reads/m84031_260504_231011_s1.hifi_reads.bc2002.bam`                                                                                                                 | md5 `0a4a60c45f1409872a6351a14354ca75` (8,907,432 reads, 144,621,006,554 bases)        |
| HG002 read index          | same URL + `.pbi`                                                                                                                                                                                                                           | md5 `f901a5b5d5e12ddc72c0d4ccc1db4bea`                                                 |
| GRCh38                    | `https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.gz`                                                                 | md5 `a08035b6a6e31780e96a34008ff21bd6`                                                 |
| HG002 GIAB small variants | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG002_NA24385_son/NISTv4.2.1/GRCh38/`: `HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz` (+ `.tbi`), `HG002_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed`     | VCF md5 `dc750b3807d4af1f7ffec852e9c2f771`; BED md5 `97265e922a97c69a0391cf3f92a89b8b` |
| HG003 HiFi reads          | `https://downloads.pacbcloud.com/public/revio/2024Q4/WGS/GIAB_trio/HG003/m84039_241002_000337_s3.hifi_reads.bc2020.bam`                                                                                                                     | md5 `f53c07efc4d95449ec003fadf3527dd7` (7,790,978 reads, 109,773,789,328 bases)        |
| HG003 read index          | same URL + `.pbi`                                                                                                                                                                                                                           | md5 `bf09ef672e09c1c893f02894c5ef5a8e`                                                 |
| HG003 GIAB small variants | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/AshkenazimTrio/HG003_NA24149_father/NISTv4.2.1/GRCh38/`: `HG003_GRCh38_1_22_v4.2.1_benchmark.vcf.gz` (+ `.tbi`), `HG003_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed`  | VCF md5 `ea98d8b9de762e050e34666462bf3452`; BED md5 `26f7a0a353c653e4e2979654586110b1` |
| GIAB stratifications v2.0 | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/release/genome-stratifications/v2.0/GRCh38/`: `v2.0-GRCh38-stratifications.tsv` and the 127 BEDs it lists, in their subdirectories                                                | TSV md5 `d698d9333c74207ac141ff272679d402`                                             |
| T2T-Q100 small variants   | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/AshkenazimTrio/analysis/NIST_HG002_DraftBenchmark_defrabbV0.019-20241113/`: `GRCh38_HG2-T2TQ100-V1.1_smvar.vcf.gz` (+ `.tbi`), `GRCh38_HG2-T2TQ100-V1.1_smvar.benchmark.bed` | VCF md5 `a77065ecb99ece71939be763d7811209`; BED md5 `77a7f0b49d8bbbab16d346cf1a086ba4` |
| SV truth                  | `https://ftp-trace.ncbi.nlm.nih.gov/ReferenceSamples/giab/data/AshkenazimTrio/analysis/NIST_HG002_DraftBenchmark_defrabbV0.019-20241113/`: `GRCh38_HG2-T2TQ100-V1.1_stvar.vcf.gz` (+ `.tbi`), `GRCh38_HG2-T2TQ100-V1.1_stvar.benchmark.bed` | VCF md5 `bdaf852698e58dcedcd4b6552d7ab47a`; BED md5 `2ea7eb62a5c7a31d7d4163d8966d07f2` |

Use the SV truth of draft V0.019: the later draft V0.020 has the same file names and other content.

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
for s in HG002_NA24385_son/NISTv4.2.1/GRCh38/HG002 HG003_NA24149_father/NISTv4.2.1/GRCh38/HG003; do
    for f in _GRCh38_1_22_v4.2.1_benchmark.vcf.gz _GRCh38_1_22_v4.2.1_benchmark.vcf.gz.tbi \
             _GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed; do
        get $G/release/AshkenazimTrio/$s$f truth/giab/$(basename $s)$f
    done
done
for f in smvar.vcf.gz smvar.vcf.gz.tbi smvar.benchmark.bed stvar.vcf.gz stvar.vcf.gz.tbi stvar.benchmark.bed; do
    get $G/data/AshkenazimTrio/analysis/NIST_HG002_DraftBenchmark_defrabbV0.019-20241113/GRCh38_HG2-T2TQ100-V1.1_$f \
        truth/q100/GRCh38_HG2-T2TQ100-V1.1_$f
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
dc750b3807d4af1f7ffec852e9c2f771  truth/giab/HG002_GRCh38_1_22_v4.2.1_benchmark.vcf.gz
97265e922a97c69a0391cf3f92a89b8b  truth/giab/HG002_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed
ea98d8b9de762e050e34666462bf3452  truth/giab/HG003_GRCh38_1_22_v4.2.1_benchmark.vcf.gz
26f7a0a353c653e4e2979654586110b1  truth/giab/HG003_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed
a77065ecb99ece71939be763d7811209  truth/q100/GRCh38_HG2-T2TQ100-V1.1_smvar.vcf.gz
77a7f0b49d8bbbab16d346cf1a086ba4  truth/q100/GRCh38_HG2-T2TQ100-V1.1_smvar.benchmark.bed
bdaf852698e58dcedcd4b6552d7ab47a  truth/q100/GRCh38_HG2-T2TQ100-V1.1_stvar.vcf.gz
2ea7eb62a5c7a31d7d4163d8966d07f2  truth/q100/GRCh38_HG2-T2TQ100-V1.1_stvar.benchmark.bed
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
for b in truth/giab/*.bed truth/q100/*.bed; do bgzip -f $b && tabix -p bed $b.gz; done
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
pbcall call -j 256 --haploid-xy --panel $PBLAB/ref/pbcall.panel $REF aligned.bam A.vcf.gz  # SNVs, indels, SVs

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
pbcall call -j 256 --haploid-xy --panel $PBLAB/ref/pbcall.panel --asm-bam hap1.bam,hap2.bam $REF lifted.bam B.vcf.gz

# C: pbalign -> pbdv
pbdv run --device gpu --gpu-id 0 -j 128 --ref $REF --output-vcf C.vcf --output-gvcf C.g.vcf aligned.bam
```

Threads as in [Method](method.md). For Cheapest:

- one thread per vCPU: `-j 64` on m7a.16xlarge, `-j 16` for pbdv on g6.4xlarge (L4);
- pbalign with `--max-memory 64G` for the contigs and the lift;
- pbcall with `--device cpu`.

## 6. Scoring

For the read set of section 5 (set `SET` again in a new shell). HG003 has only the GIAB v4.2.1 truth: no T2T-Q100 truth
and no SV truth exist for it. pbtruvari scores the SVs of A and B; pbdv (C) calls no SVs.

```bash
SET=hg002.90G
cd $PBLAB/runs/$SET
REF=$PBLAB/ref/human_GRCh38_no_alt_analysis_set.fasta
STRATA=$PBLAB/truth/strata/GRCh38/v2.0-GRCh38-stratifications.tsv
SAMPLE=$(echo ${SET%%.*} | tr a-z A-Z)                                  # HG002 or HG003
V421=$PBLAB/truth/giab/${SAMPLE}_GRCh38_1_22_v4.2.1_benchmark
SM=$PBLAB/truth/q100/GRCh38_HG2-T2TQ100-V1.1_smvar
SV=$PBLAB/truth/q100/GRCh38_HG2-T2TQ100-V1.1_stvar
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
    # aq.vcf.gz for aardvark: PASS, no symbolic alleles, biallelic
    bcftools view -f PASS -e 'ALT~"<"' q.vcf.gz | bcftools norm -m -any \
        | bcftools annotate -x INFO/SVTYPE,INFO/SVLEN,INFO/END -Oz --write-index=tbi -o aq.vcf.gz

    # small variants, GIAB v4.2.1 -> v421.summary.csv (rows SNP/INDEL PASS), small_v421/summary.tsv
    pbhappy $V421.vcf.gz q.vcf.gz --pass-only -r $REF -f ${V421}_noinconsistent.bed.gz --stratification $STRATA \
        --engine=vcfeval --threads 64 -o v421
    aardvark compare --preset small -r $REF -t $V421.vcf.gz -b ${V421}_noinconsistent.bed.gz -q aq.vcf.gz -o small_v421

    if [ $SAMPLE = HG002 ]; then
        # small variants, T2T-Q100 -> q100.summary.csv, small_q100/summary.tsv; all variants -> full/summary.tsv
        pbhappy $SM.vcf.gz q.vcf.gz --pass-only -r $REF -f $SM.benchmark.bed.gz --stratification $STRATA \
            --engine=vcfeval --star-as-ref --gender male --threads 64 -o q100
        aardvark compare --preset small -r $REF -t $SM.vcf.gz -b $SM.benchmark.bed.gz -q aq.vcf.gz -o small_q100
        aardvark compare --preset large -r $REF -t $SV.vcf.gz -b $SV.benchmark.bed.gz -q aq.vcf.gz -o full
        # SVs, T2T-Q100 -> tv/refine.variant_summary.json; truvari 4.2.2 gives the same records
        if [ $X != C ]; then
            bcftools norm -m-any -Oz --write-index=tbi -o split.vcf.gz ../../$X.vcf.gz
            pbtruvari bench --reference $REF --includebed $SV.benchmark.bed.gz --base $SV.vcf.gz --comp split.vcf.gz \
                --output tv --passonly --pick ac --dup-to-ins -j 64
            pbtruvari refine --reference $REF --regions tv/candidate.refine.bed --recount --use-region-coords \
                --use-original-vcfs --threads 64 --align mafft tv
        fi
    fi
    cd ../..
done
```

aardvark reports in `summary.tsv`, rows GT and BASEPAIR of ALL, ALL, ALL.

A or B only ([Accuracy](accuracy.md), HG002): the PASS SNPs that only one of A and B calls inside the GIAB v4.2.1
regions; of those inside the T2T-Q100 regions, how many the T2T-Q100 truth has (same position, REF and ALT).

```bash
SET=hg002.90G
cd $PBLAB/runs/$SET
export LC_ALL=C
snps() { bcftools view -v snps -i 'GT~"1"' -T $2 "${@:3}" $1 | bcftools norm -m -any \
    | bcftools query -f '%CHROM\t%POS\t%REF\t%ALT\n' | sort -u; }
V421BED=$PBLAB/truth/giab/HG002_GRCh38_1_22_v4.2.1_benchmark_noinconsistent.bed.gz
SM=$PBLAB/truth/q100/GRCh38_HG2-T2TQ100-V1.1_smvar
snps score/A/q.vcf.gz $V421BED -f PASS > A.txt
snps score/B/q.vcf.gz $V421BED -f PASS > B.txt
snps $SM.vcf.gz $SM.benchmark.bed.gz > q100.txt
comm -13 A.txt B.txt > Bonly.txt; comm -23 A.txt B.txt > Aonly.txt
for f in Bonly Aonly; do
    n=$(awk 'BEGIN{OFS="\t"} {print $1, $2-1, $2}' $f.txt | bedtools intersect -u -a - -b $SM.benchmark.bed.gz | wc -l)
    echo "$f: $n in the T2T-Q100 regions, $(comm -12 $f.txt q100.txt | wc -l) of them in its truth"
done
```

## Check your results

| Check                                  | 60 Gb                              | 90 Gb                              |
| -------------------------------------- | ---------------------------------- | ---------------------------------- |
| HG002 read set records (command below) | `13cbe0e62e5d3ad87b59121241bf666b` | `0f5f2c935447606145df3158027961fc` |
| HG003 read set records                 | `55805c5ebc7507ccf3e64df9a5cab75e` | `0e61c87330a4534748f159318007f3c8` |
| HG002 aligned BAM records, sorted      | `ba1780e7c4dba2fe197df7fa1fbdf541` | `accdc027a53fd6584668a59a3a7d7dcb` |
| HG002 pbcall VCF records (A)           | `62b8e9759dd932413f4afcc8b5765aae` | `baf25a0a8428420c41232c3a29544f8f` |
| HG002 pbcall VCF records (B)           | `daebda33e9d91a659a74b215b3e75223` | `4ff2011023adbf5e9e0c2d4af9ca3d8a` |
| HG002 pbdv VCF records (RTX PRO 6000)  | `630dd0ea119aee9c434cb63f3204df76` | `f86c78480f516dde68464f97bc8ed202` |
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
