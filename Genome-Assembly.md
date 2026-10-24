## Genome Assembly - October 27, 2026


### 0. Read QC
01. Nanopore (ONT) and PacBio Instruments (HiFi) typically give really nice QC reports out-of-the-box. Let's take a peek at some!

#### ONT
  * Sequencing QC: [Example_ONT_QC_Report.html](https://github.com/user-attachments/files/33911232/Example_ONT_QC_Report.html)

#### HiFi
  * Library QC: [library QC results-NVUS2023080304.pdf](https://github.com/user-attachments/files/33911168/library.QC.results-NVUS2023080304.pdf)
  * Sequencing QC (HiFi Movie): [SMRT Link-FPAC23H003643-1A.pdf](https://github.com/user-attachments/files/33911314/SMRT.Link-FPAC23H003643-1A.pdf)


### 01. Read Trimming (fastplong)

01. Create a conda environment.
```
conda create -n assembly fastp fastplong hifiasm oatk samtools
```

02. Link your files.
```
ln -s ../../raw_data/dd_as111_100X.fastq.gz .
```

03. Trim your Hi-C (short) reads.
```
#!/bin/bash
#SBATCH --job-name=fastp
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --mem=32G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err
#SBATCH --time=3:00:00

# activate conda environment
eval "$(conda shell.bash hook)"
conda activate fastp

# Read 1 and 2
READ_1=23ddas111_1327065_S3HiC_R1.fastq.gz
READ_2=$(basename $READ_1 | sed 's/_R1.fastq.gz/_R2.fastq.gz/')
PREFIX=$(basename $READ_1 | sed 's/_R1.fastq.gz//')

# designate trimmed reads files
TRIMMED_READ_1=$(basename $READ_1 | sed 's/_R1.fastq.gz/_trimmed_R1.fastq.gz/')
TRIMMED_READ_2=$(basename $READ_2 | sed 's/_R2.fastq.gz/_trimmed_R2.fastq.gz/')

# designate unpaired read file names
UNPAIRED_READ_1=$(basename $READ_1 | sed 's/_R1.fastq.gz/_unpaired_R1.fastq.gz/')
UNPAIRED_READ_2=$(basename $READ_2 | sed 's/_R2.fastq.gz/_unpaired_R2.fastq.gz/')

# Echo in- and outfiles in the outfiles
echo "Read 1: $READ_1"
echo "Read 2: $READ_2"
echo "Trimmed Read 1: $TRIMMED_READ_1"
echo "Trimmed Read 2: $TRIMMED_READ_2"

# Run fastp
fastp -i ${READ_1} -o ${TRIMMED_READ_1} \
        -I ${READ_2} -O ${TRIMMED_READ_2} \
        --detect_adapter_for_pe \
        --trim_poly_g \
        --thread 16 \
        --json ${PREFIX}.json \
        --html ${PREFIX}.html
```


04. Trim your long reads.
```
#!/bin/bash
#SBATCH --job-name=fastplong
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --mem=60G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edux

eval "$(conda shell.bash hook)"
conda activate fastplong
module load samtools

# Define variables
FASTQ=dd_as111_100X.fastq.gz
TRIMMED_FASTQ=$(basename $FASTQ | sed 's/.fastq.gz/.trimmed.fastq/')
FAILED_FASTQ=$(basename $FASTQ | sed 's/.fastq.gz/.FAILED.fastq/')
PREFIX=$(basename $FASTQ | sed 's/.fastq.gz//')

# Run fastplong
fastplong \
        --in $FASTQ \
        --out $TRIMMED_FASTQ \
        --disable_quality_filtering \
        --thread 16 \
        --json ${PREFIX}.fastplong-report.json \
        --html ${PREFIX}.fastplong-report.html

bgzip $TRIMMED_FASTQ
```


### 02. Assembly (hifiasm)


### 03. Assembly QC: 


### 04. Assembly QC: BUSCO

***

## Assembly Scaffolding - October 29, 2026

***

## Assembly Scaffolding - November 3, 2026

***