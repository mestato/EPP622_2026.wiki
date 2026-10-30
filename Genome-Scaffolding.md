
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
conda create -n scaffolding bwa-mem2 pairtools yahs samtools juicer=1.9.9
```

* Download the Juicebox GUI: https://github.com/aidenlab/Juicebox/wiki/Download
* Diploid Hi-C Contact Map for Lab: [Drive Link](https://drive.google.com/file/d/1lrvxQvoTqzGYdxdzv4a0X_ROooe79_HR/view?usp=drive_link)
  * This ZIP file includes:
    1) a Hi-C contact map file
    2) an assembly file to specify where contigs/scaffolds are

***

<details><summary> 1. Mapping Hi-C: Pairtools </summary>
<p>

### 1. Mapping Hi-C: Pairtools

#### From the Pairtools docs:

<img width="895" height="322" alt="image" src="https://github.com/user-attachments/assets/f3b7b51f-44b3-4058-93ec-140e6566d5fa" />

***

### Mapping Hi-C: Pairtools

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

<details><summary> 2. Scaffolding: YaHS & Hi-C Contact Maps </summary>
<p>

### 2. Scaffolding: YaHS & Hi-C Contact Maps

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

3. I highly recommend checking assembly gaps before and after scaffolding. `--no-contig-ec` reduces most of the gaps introduced during scaffolding, but it's always worth checking. 

```
for AGP in *_final.agp; do
        GAPS=$(echo $AGP | sed 's/.agp/.gaps/')
        awk 'BEGIN {OFS="\t"} $5 == "N" || $5 == "U" {gap_length = $3 - $2 + 1; print $1, $2, $3, gap_length, $6, $7}' $AGP > $GAPS
done
```

4. Download juicertools. We'll need this to process our Hi-C maps in a way that is compatible with the Juicebox GUI.
```
wget https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools.1.9.9_jcuda.0.8.jar
```

5. Now, let's create our Hi-C contact maps, so we can get to the most laborious part of genome assembly: manual scaffolding. 
```
#SBATCH --job-name=yahs_hic-maps
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00

# Go to your software directory, and then download *this* version of juicer tools. As of writing this, the 2.0 **DO NOT** work.
# cd /lustre/isaac24/scratch/zsmith10/software/
# wget https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools.1.9.9_jcuda.0.8.jar

# Load Samtools
eval "$(conda shell.bash hook)"
conda activate yahs

#-----------------------------------------------------------------------------------------------
# Specify files and paths here
#-----------------------------------------------------------------------------------------------
path2juicer=("/lustre/isaac24/scratch/zsmith10/software/")
directory=$($pwd)
path2drafts=(".")
# Draft genome & index
contigs_ref=($(ls -1 $path2drafts/*_final.fa))
contigs_fai=$(basename $contigs_ref | sed 's/.MQ0.NCE_scaffolds_final.fa/.fasta.fai/')
# Define variables
base=($(basename "$contigs_ref" | sed 's/.fa//'))
outfile=($(basename "$contigs_ref" | sed 's/.fa/.out_JBAT/'))
hic2contigs_bin=($(basename "$contigs_ref" | sed 's/_scaffolds_final.fa/.bin/'))
scaffolds_final_agp=($(basename "$contigs_ref" | sed 's/.fa/.agp/'))

#-----------------------------------------------------------------------------------------------
# Index scaffolded reference
#-----------------------------------------------------------------------------------------------
if [ -e $contigs_fai ]
then
        echo "Found draft genome index. Skipping samtools indexing."
else
        samtools faidx $contigs_ref
fi

#-----------------------------------------------------------------------------------------------
# Print sanity check
#-----------------------------------------------------------------------------------------------
echo "Using the following files..."
echo "$contigs_ref"
echo "$contigs_fai"
echo "$hic2contigs_bin"
echo "$scaffolds_final_agp"
echo "Outputting file: $outfile"

#-----------------------------------------------------------------------------------------------
# Step 1 - Create files for juicer post
#-----------------------------------------------------------------------------------------------
juicer pre \
        -a \
        -o $outfile \
        $hic2contigs_bin \
        $scaffolds_final_agp \
        $contigs_fai \
        >juicer_pre.log 2>&1

#-----------------------------------------------------------------------------------------------
# Step 2 - Create juicebox Hi-C map files for manual creation
#-----------------------------------------------------------------------------------------------
(java -jar -Xmx32G $path2juicer/juicer_tools.1.9.9_jcuda.0.8.jar pre \
        -r 1000,2500,5000,10000,25000,100000,250000,500000,1000000,2500000,5000000 \
        ${outfile}.txt \
        ${outfile}.hic.part \
        <(cat juicer_pre.log | grep PRE_C_SIZE | awk '{print $2" "$3}')) \
        && (mv ${outfile}.hic.part ${outfile}.hic)


```

5. Finally, let's generate some telomere plots, so we can use them to help guide our assembly efforts. Telomeres are highly repetitive and are often flanked by subtelomeric satellites, rDNA arrays, and other large tandem repeats. Thus, they are often low in contacts and can be difficult to place.

We won't worry too much about this today as this is just practice.
```
#!/bin/bash
#SBATCH --job-name=tidk
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=25G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=1:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate tidk

FASTA=($(ls -1 *_final.fa))
#OUTDIR=$(basename $FASTA | sed 's/.FINAL.fa/.TIDK.OUT/')
#OUTFILE=$(basename $FASTA | sed 's/.FINAL.fa//')
OUTDIR=$(basename $FASTA | sed 's/_final.fa/.TIDK.OUT/')
OUTFILE=$(basename $FASTA | sed 's/_final.fa//')

# Identifying telomeres using the Darwin Tree of Life tool.

# Search for plant telomeres across 10kb windows.

echo "Finding telomeres in ${FASTA}..."
tidk search \
        --window 10000 \
        --string CCCTAAA \
        --output $OUTFILE.CCCTAAA \
        --dir $OUTDIR.CCCTAAA \
        $FASTA
echo "Telomere report saved to ${OUTDIR}/${OUTFILE}.tsv"


# Plot telomeres
echo "Plotting telomeres..."

tidk plot \
        --tsv ${OUTDIR}.CCCTAAA/${OUTFILE}.CCCTAAA_telomeric_repeat_windows.tsv \
        --output ${OUTDIR}.CCCTAAA/${OUTFILE}.CCCTAAA

echo "Plot saved to ${OUTDIR}/${OUTFILE}.tsv"

```

6. Now, let's secure copy our contact maps and TIDK plots to our local computer and load the contact maps in Juicebox Assembly Toolkit.
```
mkdir JBAT
cd JBAT
scp '<YOUR_NETID>@dtn1.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/$USER/module3_genome_assembly/analysis/*yahs*/*JBAT*' .
scp -r '<YOUR_NETID>@dtn1.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/$USER/module3_genome_assembly/analysis/*yahs*/*TIDK*' .
```

</p>
</details>

***

<details><summary> 3. Manual Scaffolding: Juicebox </summary>
<p>

### 3. Manual Scaffolding: Juicebox (JBAT)

1. First, feel free to take a look at your Discula assembly in Juicebox! However, since it's a haploid organism, they assemble comparatively easily. 

Diploids (and polyploids) are a little more tricky, so we'll work together on manually scaffolding a different genome, so we can visualize and examine interhaplotype diversity, structural variation, and some common assembly errors.

2. Here's a set of pre-made diploid Hi-C contact map files to load in JBAT. 
  * Files: [Drive Link](https://drive.google.com/file/d/1lrvxQvoTqzGYdxdzv4a0X_ROooe79_HR/view?usp=drive_link)

3. In Juicebox, here's how we load our files:
  * 1. Select: File => Open...
  * 2. Navigate to your `JBAT` directory and upload your `.hic` file. This is your map.
  * 3. Next, select: Assembly => Import Map Assembly.
  * 4. Navigate to your `JBAT` directory and upload your `.assembly` file. This puts your map in order.
  * 5. If you have a `.review.assembly` from where you saved your work previously, you MUST upload the `.hic` and `.assembly` files FIRST. Then, you can upload your modified assembly via: Assembly => Import Modified Assembly. 

</p>
</details>

***