## Genome Assembly - October 27, 2026


### 0. Read QC
01. Nanopore (ONT) and PacBio Instruments (HiFi) typically give really nice QC reports out-of-the-box. Let's take a peek at some!

#### ONT
  * Sequencing QC: [Example_ONT_QC_Report.html](https://github.com/user-attachments/files/33911232/Example_ONT_QC_Report.html)

#### HiFi
  * Library QC: [library QC results-NVUS2023080304.pdf](https://github.com/user-attachments/files/33911168/library.QC.results-NVUS2023080304.pdf)
  * Sequencing QC (HiFi Movie): [SMRT Link-FPAC23H003643-1A.pdf](https://github.com/user-attachments/files/33911314/SMRT.Link-FPAC23H003643-1A.pdf)


### 01. Read Trimming (fastplong)


01. Link your files!
```
ln -s ../../raw_data/dd_as111_100X.fastq.gz .
```

02. Trim your reads.
```
eval "$(conda shell.bash hook)"
conda activate fastplong
module load samtools

# Define variables
FASTQ=dd_as111_100X.fastq.gz
TRIMMED_FASTQ=$(basename $ONT_FASTQ | sed 's/.fastq.gz/.trimmed.fastq/')
FAILED_FASTQ=$(basename $ONT_FASTQ | sed 's/.fastq.gz/.FAILED.fastq/')

# Run fastplong
fastplong \
        --in $ONT_FASTQ \
        --out $TRIMMED_ONT_FASTQ \
        --disable_quality_filtering \
        --length_required 100 \
        --thread 16 \
        --json ${ONT_PREFIX}.fastplong-report.json \
        --html ${ONT_PREFIX}.fastplong-report.html
```


### 02. Assembly (hifiasm)


### 03. Assembly QC: 


### 04. Assembly QC: BUSCO

***

## Assembly Scaffolding - October 29, 2026

***

## Assembly Scaffolding - November 3, 2026

***