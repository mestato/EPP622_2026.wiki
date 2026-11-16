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
#SBATCH --mail-user=mstaton1@utk.edu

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
* --sjdbOverhang specifies the length of the genomic sequence around the annotated junction to be used in constructing the splice junctions database. Ideally, this length should be equal to the ReadLength-1, where ReadLength is the length of the reads. For instance, for Illumina 2x100b paired-end reads, the ideal value is 100-1=99. In case of reads of varying length, the ideal value is max(ReadLength)-1. In most cases, the default value of 100 will work as well as the ideal value.

Once that completes, lets run the mapping. Neat fact about STAR - we can not only map but get read counts at the same time. We can also give it all our read pairs at once.

Start by creating a manifest.tsv file with all our reads paired up and separated by a tab. Its not wrapping well here but the idea is:
```
/path/to/read1 tab /path/to/read2
```
For our dataset
```
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_0h_rep1_1.fastq.gz	/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_0h_rep1_2.fastq.gz
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_0h_rep2_1.fastq.gz	/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_0h_rep2_2.fastq.gz
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_0h_rep3_1.fastq.gz	/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_0h_rep3_2.fastq.gz
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_3h_rep1_1.fastq.gz	/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_3h_rep1_2.fastq.gz
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_3h_rep2_1.fastq.gz	/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_3h_rep2_2.fastq.gz
/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_3h_rep3_1.fastq.gz	/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/Col_3h_rep3_2.fastq.gz
```
Next our slurm script
```
```
