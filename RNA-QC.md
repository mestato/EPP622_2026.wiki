Log into isaac and make a directory for this project.
```
cd /lustre/isaac24/proj/UTK0505/YOURUSERNAME
mkdir rnaseq
cd rnaseq
mkdir 1_fastqc
```

Start with installing the software we will need
```
conda create -n rnaseq multiqc fastqc star
conda activate rnaseq
```

Lets use the isaac slurm system to run our fastqc and multiqc code.
```
#!/bin/bash
#SBATCH --job-name fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mstaton1@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# make output dir if it doesn't already exist
mkdir -p fastqc_output

# Run fastplong on each of two sequence sets
for R1 in /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*1.fastq.gz
do
    # Get R2 name by switching the _1 with _2, retaining the full path
    R2="${R1/_1.fastq/_2.fastq}"

    fastqc --outdir ./fastqc_output -t 4 $R1 $R2
    multiqc ./fastqc_output
done
```

Remember to submit, use `sbatch` and to check on progress, use `squeue --me`
