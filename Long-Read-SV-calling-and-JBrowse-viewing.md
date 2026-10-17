Set up. 
```
mkdir 03_cutesv
cd 03_cutesv

```
slurm script. using recommended hifi params from cutesv documentation, also not specifying memory, cutesv doesn't need much ram.
```
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=youruserid@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# We need working directories, separate for each sample, for cutesv
# make if they don't exist
mkdir -p AppSpring2_workdir
mkdir -p CherBrave3_workdir

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/youruserid/module3/02_minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  cuteSV \
  $BAM \
  /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --threads 8

done
```

