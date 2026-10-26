
## Assembly Scaffolding - October 29, 2026

<details><summary> Hi-C Contact Map for Discula destructiva </summary>
<p>

<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/1716c9de-8da5-4783-91d1-0ff26beab4fc" />

</p>
</details>

***

### Set up:

* Conda Environments:
```
conda create -n scaffolding bwa-mem2 pairtools yahs samtools juicer
```


***

<details><summary> Mapping Hi-C: Pairtools </summary>
<p>

From the pairtools docs:

<img width="895" height="322" alt="image" src="https://github.com/user-attachments/assets/f3b7b51f-44b3-4058-93ec-140e6566d5fa" />


1. Once we have our draft assembly put together, we can align our Hi-C data and get started on some 3D genomics! First, we link our draft assembly and trimmed Hi-C reads over.
```
ln -s ../02_hifiasm/*p_ctg.fasta .
ln -s ../02_hifiasm/*R?.fastq.gz .
```

2. To run pairtools, it requires a chromosome sizes file, which is basically a partial samtools index. Let's index our reference and generate the chrom_size file.
```
# Define draft reference assembly
REF=*fasta

# Index
samtools faidx $REF
bwa-mem2 index $REF

# Create chromosome sizes
cut -f1,2 ${REF}.fai > $CHROM_SIZES

```

3. Hi-C reads are--by nature--chimaeric due to their proximity ligations. Thus, we cannot simply map the reads like normal Illumina data.

Pairtools has extensive documentation on the theory behind their algorithms that is slightly too advanced to dig into here.

```
#!/bin/bash
#SBATCH --job-name=pairtools
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=20
#SBATCH --mem=60G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --array=0
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

# Load environment
eval "$(conda shell.bash hook)"
conda activate scaffolding

# Set variable names
HIC_READ1=$(ls -1 *_R1.fastq.gz)
HIC_READ2=$(basename $HIC_READ1 | sed 's/R1/R2/')
REF=${REF[SLURM_ARRAY_TASK_ID]}
SAM=$(basename $REF | sed 's/.fasta/.sam/')
CHROM_SIZES=$(basename $REF | sed 's/.fasta/.chrom_sizes.txt/')
PAIRS=$(basename $REF | sed 's/.fasta/.pairs.gz/')
PAIRS_SORTED=$(basename $REF | sed 's/.fasta/.sorted.pairs.gz/')
PAIRS_DEDUP=$(basename $REF | sed 's/.fasta/.dedup.pairs.gz/')
PAIRS_DUP=$(basename $REF | sed 's/.fasta/.dup.pairs.gz/')
PAIRS_UNMAPPED=$(basename $REF | sed 's/.fasta/.unmapped.pairs.gz/')
PAIRS_STATS=$(basename $REF | sed 's/.fasta/.dedup.stats/')
PAIRS_DEDUP_FILTERED=$(basename $REF | sed 's/.fasta/.MQ10.dedup.pairs.gz/')

# Run HiC Mapping Pipeline

# Sanity check
echo $REF
echo $HIC_READ1
echo $HIC_READ2
echo $CHROM_SIZES
echo $PAIRS_DEDUP
echo $PAIRS_DEDUP_FILTERED

# Run pipeline
# Bwa settings:
# -SP - skips pairing and mate rescue
# -a - reports ALL alignments, not just the best one
# -K - sets the batch size for reproducibility
# -t 40 - threads!
# Parse 2 essentially rescues internal ligation junction pairs.
# The following settings treat each pair as if they were unique, even when nested inside complex walks.

bwa-mem2 mem \
        -SP \
        -K 320000000 \
        -t 100 \
        $REF \
        $HIC_READ1 \
        $HIC_READ2 | \
pairtools parse2 \
        -c $CHROM_SIZES \
        --flip \
        --drop-sam \
        --add-columns mapq,pos5,pos3,dist_to_5,dist_to_3,cigar,matched_bp,read_len \
        --add-pair-index \
        --report-position outer \
        --report-orientation pair | \
pairtools sort | \
pairtools dedup \
        --output $PAIRS_DEDUP \
        --output-dups $PAIRS_DUP \
        --output-unmapped $PAIRS_UNMAPPED \
        --output-stats $PAIRS_STATS
```


</p>
</details>

***

<details><summary> Scaffolding: YaHS </summary>
<p>

1. Link your files over!
```
# Link pairs
ln -s ../08_pairtools/*.dedup.pairs.gz .

# Link draft assemblies
ln -s ../08_*/*diploid*fasta .

# Link draft assembly indexes
ln -s ../08_pairtools/*diploid*fasta.fai .
```

2. Yaaaaas, time to run Yet Another Hi-C Scaffolding tool (YaHS). 
```
#!/bin/bash
#SBATCH --job-name=yahs
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=5
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

# Load environment
eval "$(conda shell.bash hook)"
conda activate yahs

# Make outdir because there are many outfiles from YaHS
OUTDIR=($pwd)

# Specify files
DRAFT_ASM_DIPLOID=$(ls -1 *diploid*.fasta)
DEDUP_PAIRS_DIPLOID=$(ls -1 *diploid*.dedup.pairs.gz)
SCAFFOLDED_DRAFT_DIPLOID=$(echo "$DRAFT_ASM_DIPLOID" | sed 's/.fasta/.MQ0.NCE/')

# Contig assembly
yahs \
        $DRAFT_ASM_DIPLOID \
        $DEDUP_PAIRS_DIPLOID \
        --file-type pa5 \
        --telo-motif AAACCCT \
        --no-contig-ec \
        -o $SCAFFOLDED_DRAFT_DIPLOID
```

  * `--file-type: pa5` specifies the .pairs format.
  * `--telo-motif AAACCCT` specifies the typical motif for plant telomeres. These differ across taxa, but the canonical motifs are broadly conserved to Kingdom/Phylum level.
  * `--no-contig-ec` prevents YaHS from breaking contigs assembled by hifiasm. I always start here because assemblers are more generally more trustworthy than scaffolders. If I see minor phasing issues, I will manually break contigs/scaffolds. If there are extensive phasing issues, I will try allowing YaHS to break contigs. 


</p>
</details>

***