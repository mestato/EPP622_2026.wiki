Starting on sphinx from this directory: `/lustre/isaac24/proj/UTK0505/yourusesrid` with conda using the snps environment.

## Fastp

Get set up. make a new analysis folder for this and symbolically link the input files
```
cd analyses
mkdir 02_fastp
cd 02_fastp
ln -s ../../raw_data/*gz .
mkdir fastp_trimmed
```

Lets run one sample first. We can generate two types of output - html and json. If we want to use MultiQC later, we need to name the json output files matching the pattern *.fastp.json 
```
fastp   --in1 21_FP_OH_FSB_F_10_R1.fastq.gz \
        --out1 21_FP_OH_FSB_F_10_R1.trimmed.fastq.gz \
        --in2 21_FP_OH_FSB_F_10_R2.fastq.gz \
        --out2 21_FP_OH_FSB_F_10_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json 21_FP_OH_FSB_F_10_R1.fastp.json \
        --html 21_FP_OH_FSB_F_10_R1.fastp.html 
```
It autodetected our adapter which is convenient. Secure copy the html to your laptop to check out the results.

Now lets run all the samples. Create a run_fastp.sh file. (AI can help). This will take quite some time.
```
#!/bin/bash
# run_fastp.sh
# Run fastp on every pair of paired-end FASTQ files in this folder.
# Usage:  bash run_fastp.sh

# Stop the script immediately if any command fails.
set -e

# Make a folder to hold the fastp reports (the -p means "don't complain if it already exists").
mkdir -p fastp_reports
mkdir -p trimmed

# Loop over every R1 file in the current directory.
# The * is a wildcard: it matches ANY text, so this matches all 10 R1 files.
for R1 in *_R1.fastq.gz
do
    # Build the matching R2 filename by swapping "_R1" for "_R2" in the name.
    # The ${VAR/old/new} syntax replaces the first match of "old" with "new".
    R2="${R1/_R1/_R2}"

    # Build a short sample name by chopping "_R1.fastq.gz" off the end.
    # The ${VAR%pattern} syntax removes "pattern" from the END of the value.
    # Example: 21_FP_OH_FSB_F_10_R1.fastq.gz  ->  21_FP_OH_FSB_F_10
    SAMPLE="${R1%_R1.fastq.gz}"

    # Print a message so we can watch the progress in the terminal.
    echo "Now processing sample: $SAMPLE"

    # Safety check: make sure the R2 file actually exists before running fastp.
    if [ ! -f "$R2" ]; then
        echo "  WARNING: no R2 file found for $R1 -- skipping."
        continue    # "continue" jumps to the next sample in the loop
    fi

    # This is the fastp command, with the filenames replaced by variables.
    fastp \
        --in1 "$R1" \
        --out1 trimmed/"$SAMPLE"_R1.trimmed.fastq.gz \
        --in2 "$R2" \
        --out2 trimmed/"$SAMPLE"_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json fastp_reports/"$SAMPLE".fastp.json \
        --html fastp_reports/"$SAMPLE".fastp.html


done

echo "All done! Reports are in the fastp_reports/ folder."

```
Run the script.

## Screen
What if you want this to run and you want to walk away and return later? We can use screen for that. GNU Screen is a terminal multiplexer that lets you run a bash shell or other commands and keep them active in the background even if you disconnect. 

Basic Screen Commands
* Start a new session: Type `screen`.
* Start a named session: Type `screen -S myname`
* List active sessions: Type `screen -ls`
* Reattach to a session: Type `screen -r` or `screen -r myname`
* Detach from inside a session: Press Ctrl + A then D. 

Example for our bash script above.

```
screen -S fastp
bash run_fastq.sh
Ctrl + A D
```
Now you can exit. Come back later to see if the job finished or had any errors.
```
screen -r fastp
```
       
### For Homework:
1. Run multiqc on the output json files from fastp and see what it says.
2. Rerun fastqc and multiqc on the trimmed files. Did fastp fix the reports? Doing this is best practice to make sure fastq fixed anything that needed fixing.

## BWA-MEM2

Next we will run bwa-mem2 to map the trimmed files to the reference genome. From analyses dir
```
mkdir 03_bwamem2
cd 03_bwamem2
```

If you were starting from scratch, you would index the reference genome. I have already done this for you, so you don't have to do it and wait on it (it took about 5 minutes). Here is what i did:

YOU DO NOT HAVE TO DO THIS
```
ln -s /lustre/isaac24/proj/UTK0505/module2_data/reference_genome/Fraxinus_pennsylvanica_PE-57.fasta .
bwa-mem2 index Fraxinus_pennsylvanica_PE-57.fasta
```
INSTEAD YOU CAN LINK TO THE FILES HERE
```
ln -s /lustre/isaac24/proj/UTK0505/module2_data/reference_genome/Fraxinus_pennsylvanica_PE-57.fasta* .
```

We also need our trimmed files.
```
ln -s ../02_fastq/trimmed/*trimmed.fastq.gz .
```

Now lets map one read set to see how it works.
```
bwa-mem2 mem \
Fraxinus_pennsylvanica_PE-57.fasta \
 21_FP_OH_FSB_F_10_R1.trimmed.fastq.gz \
 21_FP_OH_FSB_F_10_R2.trimmed.fastq.gz \
 > 21_FP_OH_FSB_F_10.sam

```
We are doing this so we can look at the sam (do a head and a tail) but it is actually a very bad idea - we want to go straight to a sorted bam.
```
    bwa-mem2 mem \
        -t 2 \
        -R "@RG\tID:21_FP_OH_FSB_F_10\tSM:21_FP_OH_FSB_F_10\tPL:ILLUMINA"
        Fraxinus_pennsylvanica_PE-57.fasta \
        21_FP_OH_FSB_F_10_R1.trimmed.fastq.gz \
        21_FP_OH_FSB_F_10_R2.trimmed.fastq.gz \
      | samtools sort \
        -@ 2 \
        -o 21_FP_OH_FSB_F_10_R1.sorted.bam \
        -

    # Build an index (.bai) so genome browsers like IGV can jump to a region
    # without reading the whole file.
    samtools index 21_FP_OH_FSB_F_10_R1.sorted.bam
```
How much smaller is the bam than the sam?