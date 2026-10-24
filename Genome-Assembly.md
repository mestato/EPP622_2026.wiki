## Genome Assembly - October 27, 2026


### 01. Read QC
01. Nanopore (ONT) and PacBio Instruments (HiFi) typically give really nice QC reports out-of-the-box. Let's take a peek at some.

#### ONT


#### HiFi
  * Library QC: [library QC results-NVUS2023080304.pdf](https://github.com/user-attachments/files/33911168/library.QC.results-NVUS2023080304.pdf)
  * Sequencing QC: [Example_HiFi_QC.zip](https://github.com/user-attachments/files/33911179/Example_HiFi_QC.zip)

### 02. Trimming (fastplong)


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


### 03. Assembly (hifiasm)


### 04. Assembly QC: 


### 05. Assembly QC: BUSCO


