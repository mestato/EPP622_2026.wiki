Get back to your rnaseq directory
```
/lustre/isaac24/proj/UTK0505/YOURUSERID/rnaseq/
```

We're going to map with star, make a folder
```
mkdir 02_star
cd 02_star
```

Lets start by making an index for the reference genome. This only takes about a minute but since we're using lots of threads, lets go ahead and use slurm
```
#!/bin/bash
#SBATCH --job-name star_index
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=YOURUSERID@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

mkdir -p Star_index

STAR \
--runMode genomeGenerate \
--genomeDir ./Star_index \
--genomeFastaFiles /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/GCA_000001735.2_TAIR10.1_genomic.fna \
--runThreadN 8 \
--genomeSAindexNbases 12 \
--sjdbGTFfile /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbGTFtagExonParentGene gene \
--sjdbGTFtagExonParentGeneName locus_tag \
--sjdbOverhang 149

```

Param explanations
* --runMode: genomeGenerate mode directs STAR to run genome indices generation job.
* --genomeDir: /path/to/store/genome_indices
* --genomeFastaFiles: /path/to/FASTA_file. Multiple reference sequences (chromosomes) are allowed for each fasta file.
* --runThreadN: number of threads (depends on available cores , set at top to match)
* --genomeSAindexNbases: "length (bases) of the SA pre-indexing string. Typically between 10 and 15. Longer strings will use much more memory, but allow faster searches. For small genomes, the parameter –genomeSAindexNbases must be scaled down to min(14, log2(GenomeLength)/2 - 1)." - STAR manual
* --sjdbGTFfile: /path/to/GTF_file (path to annotation file) STAR can be run without annotations but is not recommended.
* In general, for --sjdbGTFfile files STAR only processes lines which have --sjdbGTFfeatureExon (=exon by default) in the 3rd field (column). The exons are assigned to the transcripts using parent-child relationship defined by the --sjdbGTFtagExonParentTranscript (=transcript id by default) GTF/GFF attribute.
* --sjdbGTFtagExonParentTranscript: For GFF3 formatted annotations you need to use "Parent".
* --sjdbGTFtagExonParentGene GTF attribute name for parent gene ID (default ”gene id” works for GTF files)
* --sjdbOverhang specifies the length of the genomic sequence around the annotated junction to be used in constructing the splice junctions database. Ideally, this length should be equal to the ReadLength-1, where ReadLength is the length of the reads. For instance, for Illumina 2x100b paired-end reads, the ideal value is 100-1=99. In case of reads of varying length, the ideal value is max(ReadLength)-1. In most cases, the default value of 100 will work as well as the ideal value.


Once that completes, lets run the mapping. Neat fact about STAR - we can not only map but get read counts at the same time. Our slurm script needs more memory for mapping, asking for 64Gb.
```
#!/bin/bash
#SBATCH --job-name star
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=YOURUSERID@utk.edu
#SBATCH --mem=64G

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run star on each of the sequence sets
for R1 in /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*1.fastq.gz
do
    # Get R2 name by switching the _1 with _2, retaining the full path
    R2="${R1/_1.fastq/_2.fastq}"

    # Build a short sample name.
    # Step 1: ${VAR##*/} removes everything up to and including the last "/", i.e. remove path
    # Step 2: ${VAR%pattern} removes "pattern" from the END, leaving just the sample name
    SAMPLE="${R1##*/}"
    SAMPLE="${SAMPLE%_1.fastq.gz}"

    echo "$R1 $R2 $SAMPLE"

    STAR \
     --genomeDir ./Star_index \
     --readFilesIn $R1 $R2 \
     --readFilesCommand zcat \
     --outFileNamePrefix ${SAMPLE}. \
     --outSAMtype BAM SortedByCoordinate \
     --runThreadN 8 \
     --outTmpDir ./tmp_${SAMPLE}

done
```
* With --quantMode GeneCounts option STAR will count number reads per gene while mapping. A read is counted if it overlaps (1nt or more) one and only one gene. Both ends of the paired-end read are checked for overlaps. This didn't work in my test so we'll do feature counts next. To get it to work in the future, the problem is in indexing and getting the index to find the gene names in the gff3.
* --genomeDir: /path/to/genome_indices_directory
* --readFilesIn: /path/to/FASTQ_file (RNA-seq data). If the read files are compressed, use the --readFilesCommand UncompressionCommand option, where UncompressionCommand - for gzipped files (*.gz) use --readFilesCommand zcat 
* --outFileNamePrefix: prefix for all output files. You will need to add a period at the end to separate your sample name from STAR's output file extensions.
* --outSAMtype: output filetype (SAM default), we want sorted bam
* --runThreadN: number of threads / cores
* --outTmpDir  path to a directory that will be used as temporary by STAR - good to use when mapping multple samples so there isn't a collision in the tmp dir

Mapping stats per sample can be found in *.Log.final.out and counting stats in *.ReadsPerGene.out.tab. These can also be aggregated with multiqc for a final report. 
```
multiqc .
```

### Feature Counts

Install
```
conda activate rnaseq
conda install subread
```
Make a new folder
```
mkdir 03_featureCounts
cd 03_featureCounts
```

Write our slurm script, featureCounts.qsh
```
#!/bin/bash
#SBATCH --job-name ftrCnts
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=YOURUSERID@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run star on each of the sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/YOURUSERID/rnaseq/2_star/*bam
do

    # Build a short sample name. ../02_star/Col_0h_rep1Aligned.sortedByCoord.out.bam
    # Step 1: ${VAR##*/} removes everything up to and including the last "/", i.e. remove path
    # Step 2: ${VAR%pattern} removes "pattern" from the END, leaving just the sample name
    SAMPLE="${BAM##*/}"
    SAMPLE="${SAMPLE%Aligned.sortedByCoord.out.bam}"

    echo "$BAM $SAMPLE"

    featureCounts \
    -p \
    -s 2 \
    -T 8 \
    -t gene \
    -g ID \
    -F GTF \
    -a /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
    -o ${SAMPLE}.counts.txt \
    $BAM
done
```

Submit it. You can multiqc these results as well.



