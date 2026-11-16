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
#SBATCH --mail-user=YOURUSERID@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# make output dir if it doesn't already exist
mkdir -p fastqc_output

# run fastqc on all files
fastqc --outdir ./fastqc_output -t 4 /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*.fastq.gz

# summarize with multiqc
multiqc ./fastqc_output
```

Remember to submit, use `sbatch` and to check on progress, use `squeue --me`

My job took about 20 minutes. Once its done, secure copy the files to your laptop and view them. Remember, fastqc is tuned to whole genome shotgun short reads, so its "pass/fail" metrics aren't going to be relevant in some cases. 
