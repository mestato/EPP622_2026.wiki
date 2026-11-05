
## Genome Annotation - November 5, 2026

### Next up, we'll be looking at predicting functional elements of the genome! 

***

### Project Set-Up
```
mkdir -p module3_genome_annotations
mkdir -p module3_genome_annotations/analysis
mkdir -p module3_genome_annotations/analysis/01_helixer
```

```
# Directory
/lustre/isaac24/proj/UTK0505/zsmith10/module3_genome_annotations

# Tree Structure
.
└── analysis
    └── 01_helixer
    └── 02_qc
```

* Conda environment(s)
```
# Here's the main environment
conda create -n annotation apptainer gffread compleasm

# I recommend installing agat separately... it's a beast and takes forever to install
conda create -n agat agat
```

***

<details><summary> 01. Containers: An Alternative to Conda </summary>

### 01. Containers: An Alternative to Conda

<img width="718" height="520" alt="image" src="https://github.com/user-attachments/assets/2a51b73e-8757-474e-bf14-ff92649bd45f" />

***

1. Some software isn't hosted (or maintained) as a conda environment. Oftentimes, these tools will be maintained as either a conda environment or a Docker container. However, to actually use Docker, you must have `sudo` access, which we do not have on ISAAC-NG.

2. To circumvent this issue, we'll be using `apptainer` (formerly known as `singularity`). Singularity still exists, but they are now two different pieces of software. 

3. So, let's navigate to our analysis directory install an `apptainer` environment with a little help from `conda`. 
```
# Change directories
mkdir -p /lustre/isaac24/proj/UTK0505/$USER/module3_genome_annotations/analysis/01_helixer
cd /lustre/isaac24/proj/UTK0505/$USER/module3_genome_annotations/analysis/01_helixer

# Create environment
conda create -n apptainer apptainer

# Now activate your apptainer environment.
conda activate apptainer
```

4. Great, now let's download a software "image" (which is what a containerized software files are called when you download them onto the server). These are typically `.sif` files. The repository quay.io is the primary repository I use for downloading containers.

5. To start, go to [quay.io](quay.io).
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/baa07164-ad89-491e-9985-1734db644c72" />

6. Next, search for `helixer` in the search bar.
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/5364b45b-0466-438a-9ace-01e3576a2e8e" />

7. This will show us the helixer software image repository.
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/9ef0dd32-9a75-4ac1-8c83-e8d20e3288e8" />

8. Click on the repository, and you'll see the following. Note the red box showing the "Tag" icon, which is what we're interested in. Click on it.
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/e1f8be95-57f6-4fb3-a633-4b54acb0041f" />

9. There's just one image for helixer, but often there are many images for different versions. Here, I've outlined the download button in red. Click on it.
<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/a88266d4-aea5-45e6-bbdc-6d9f823d7bb1" />

10. Now, let's select it.
<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/098e3889-f810-4d14-8343-c52ad7b96984" />

11. This gives us the correct container tag that we'll need to download this software image.
```
quay.io/biocontainers/helixer-docker:helixer_v0.3.2_cuda_11.8.0-cudnn8
```

<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/633293e9-cd35-4834-b9c5-8b9f1ae8d70e" />

12. Now, we can use `apptainer` to download this `docker` image. Here's how we do this.
```
apptainer pull docker://quay.io/biocontainers/helixer-docker:helixer_v0.3.2_cuda_11.8.0-cudnn8

```

13. In the next section, we'll put this software image to use!

</p>
</details>

***

<details><summary> 02. Helixer: Gene Annotation with Neural Networks </summary>

### 02. Helixer: Gene Annotation with Neural Networks

<img width="187" height="63" alt="image" src="https://github.com/user-attachments/assets/d72f64e4-185c-42c7-a792-0f12ed31c9ad" />

1. First, let's make sure we understand how to access containerized software. Remember, when you access your container, you are launching a small virtual environment that can only access the software within it. Here's how we check our software commands.
```
# Usage: apptainer exec -B <working directory> <container_image.sif> <software name & software commands as usual>

apptainer exec \
    -B $PWD \
    helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
    helixer --help
```

* `-B` allows you to bind directories to the container. If you don't do this, your containerized software can't see your files. You can add multiple paths by simply adding additional `-B <absolute_path_to_directory>` to your command.

2. Let's copy over our assembly FASTA for _Discula destructiva_. I've put a copy of it for you at the following path to copy over.
```
cp /lustre/isaac24/proj/UTK0505/module3_genome_assembly_data/dd_as111_assembly.hic.p_ctg.fasta .
```

3. Now, let's annotate! Helixer can be used either on CPUs or GPUs for extra speed! I've included an example SLURM script for both below.

* CPU Version:

```
#!/bin/bash
#SBATCH --job-name=helixer_CPU
#SBATCH --account ACF-UTK0011
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=10
#SBATCH --mem=50G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate annotation

apptainer exec \
    -B $PWD \
    helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
    Helixer.py \
        --lineage fungi \
        --fasta-path $PWD/dd_as111_assembly.hic.p_ctg.fasta \
        --species Discula_destructiva \
        --gff-output-path $PWD/dd_as111_assembly.hic.p_ctg.gff3
```

* GPU Version: Note that when using a GPU, you sometimes need to know its name. `v100s` is the model of GPU on most of the `campus-gpu` nodes.

```
#!/bin/bash
#SBATCH --job-name=helixer_GPU
#SBATCH --account ACF-UTK0011
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=10
#SBATCH --mem=50G
#SBATCH --gpus-per-node=v100s:1
#SBATCH --partition=campus-gpu
#SBATCH --qos=campus-gpu
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate annotation

apptainer exec \
    -B $PWD \
    helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
    Helixer.py \
        --lineage fungi \
        --fasta-path $PWD/dd_as111_assembly.hic.p_ctg.fasta \
        --species Discula_destructiva \
        --gff-output-path $PWD/dd_as111_assembly.hic.p_ctg.gff3
```


</p>
</details>

***

<details><summary> 02. Evaluating Annotation Quality </summary>
<p>

Here, we're going to take a whirlwind tour of a few tools you all have seen previously.

1. Let's link over our assembly FASTA and annotation GFF.
```
ln -s ../01_helixer/*fasta .
ln -s ../01_helixer/*gff .
```

2. Next we'll need to make a FASTA of just our proteins, which we can use the FASTA and GFF to accomplish with GFFREAD.
```
#!/bin/bash
#SBATCH --job-name=gffread
#SBATCH --account ACF-UTK0011
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=15G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=1:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate annotation

gffread \
    dd_as111_assembly.hic.p_ctg.gff3 \
    -g dd_as111_assembly.hic.p_ctg.fasta \
    -y dd_as111_assembly.hic.p_ctg.PROTEINS.fasta
```

3. Now, let's run compleasm on our proteins to see how complete our annotation is. It's nice to compare this with your nuclear genome as the results are often a bit different!
```
#!/bin/bash
#SBATCH --job-name=compleasm
#SBATCH --nodes=1
#SBATCH --ntasks=12
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate compleasm

ASM="dd_as111_assembly.hic.p_ctg.PROTEINS.fasta"
LINEAGE="sordariomycetes_odb12"
OUTDIR=$(basename $ASM | sed 's/.fasta/.COMPLEASM/')

echo "$ASM"
echo "$OUTDIR"
echo "$LINEAGE"


# Run compleasm -- make sure you have version 0.2.8
compleasm --version

compleasm \
        protein \
        -a $ASM \
        -o $OUTDIR \
        -t 12 \
        -l $LINEAGE
```

* Results
```
## lineage: sordariomycetes_odb12
S:97.73%, 4390
D:1.18%, 53
F:0.45%, 20
M:0.65%, 29
N:4492
```

4. Now, while compleasm is running, let's generate some basic statistics on our GFF file with gffcompare.
```
!/bin/bash
#SBATCH --job-name=agat
#SBATCH --account ACF-UTK0011
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=15G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=1:00:00
#SBATCH -o outfiles/%x_%A_%a.out
#SBATCH -e outfiles/%x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate annotation

agat_sp_statistics.pl \
        --gff dd_as111_assembly.hic.p_ctg.gff3 \
        -o dd_as111_assembly.hic.p_ctg.stats.txt
```

* Results:
```
--------------------------------------------------------------------------------

------------------------------------- mrna -------------------------------------
Number of gene                                              14033
Number of mrna                                              14033
Number of mrnas with utr both sides                         14033
Number of mrnas with at least one utr                       14033
Number of cds                                               14033
Number of exon                                              41624
Number of five_prime_utr                                    14033
Number of three_prime_utr                                   14033
Number of exon in cds                                       39236
Number of exon in five_prime_utr                            15609
Number of exon in three_prime_utr                           14766
Number of intron in cds                                     25203
Number of intron in exon                                    27591
Number of intron in five_prime_utr                          1576
Number of intron in three_prime_utr                         733
Number gene overlapping                                     1229
Number of single exon gene                                  2991
Number of single exon mrna                                  2991
mean mrnas per gene                                         1.0
mean cdss per mrna                                          1.0
mean exons per mrna                                         3.0
mean five_prime_utrs per mrna                               1.0
mean three_prime_utrs per mrna                              1.0
mean exons per cds                                          2.8
mean exons per five_prime_utr                               1.1
mean exons per three_prime_utr                              1.1
mean introns in cdss per mrna                               1.8
mean introns in exons per mrna                              2.0
mean introns in five_prime_utrs per mrna                    0.1
mean introns in three_prime_utrs per mrna                   0.1
Total gene length (bp)                                      27033460
Total mrna length (bp)                                      27033460
Total cds length (bp)                                       18941127
Total exon length (bp)                                      24437832
Total five_prime_utr length (bp)                            2549360
Total three_prime_utr length (bp)                           2947345
Total intron length per cds (bp)                            2317206
Total intron length per exon (bp)                           2595628
Total intron length per five_prime_utr (bp)                 181948
Total intron length per three_prime_utr (bp)                85510
mean gene length (bp)                                       1926
mean mrna length (bp)                                       1926
mean cds length (bp)                                        1350
mean exon length (bp)                                       587
mean five_prime_utr length (bp)                             182
mean three_prime_utr length (bp)                            210
mean cds piece length (bp)                                  483
mean five_prime_utr piece length (bp)                       163
mean three_prime_utr piece length (bp)                      200
mean intron in cds length (bp)                              92
mean intron in exon length (bp)                             94
mean intron in five_prime_utr length (bp)                   115
mean intron in three_prime_utr length (bp)                  117
median gene length (bp)                                     1736
median mrna length (bp)                                     1736
median cds length (bp)                                      261
median exon length (bp)                                     368
median five_prime_utr length (bp)                           163
median three_prime_utr length (bp)                          209
median cds piece length (bp)                                261
median five_prime_utr piece length (bp)                     163
median three_prime_utr piece length (bp)                    209
median intron in cds length (bp)                            71
median intron in exon length (bp)                           72
median intron in five_prime_utr length (bp)                 76
median intron in three_prime_utr length (bp)                75
90 percentile gene length (bp)                              3345
90 percentile mrna length (bp)                              3345
90 percentile cds length (bp)                               1185
90 percentile exon length (bp)                              1407
90 percentile five_prime_utr length (bp)                    318
90 percentile three_prime_utr length (bp)                   362
90 percentile cds piece length (bp)                         1185
90 percentile five_prime_utr piece length (bp)              318
90 percentile three_prime_utr piece length (bp)             362
90 percentile intron in cds length (bp)                     141
90 percentile intron in exon length (bp)                    147
90 percentile intron in five_prime_utr length (bp)          223
90 percentile intron in three_prime_utr length (bp)         230
Longest gene (bp)                                           17313
Longest mrna (bp)                                           17313
Longest cds (bp)                                            16839
Longest exon (bp)                                           15528
Longest five_prime_utr (bp)                                 1539
Longest three_prime_utr (bp)                                1280
Longest cds piece (bp)                                      15324
Longest five_prime_utr piece (bp)                           1539
Longest three_prime_utr piece (bp)                          1280
Longest intron into cds part (bp)                           1998
Longest intron into exon part (bp)                          1998
Longest intron into five_prime_utr part (bp)                840
Longest intron into three_prime_utr part (bp)               897
Shortest gene (bp)                                          107
Shortest mrna (bp)                                          107
Shortest cds piece (bp)                                     1
Shortest five_prime_utr piece (bp)                          1
Shortest three_prime_utr piece (bp)                         1
Shortest intron into cds part (bp)                          30
Shortest intron into exon part (bp)                         30
Shortest intron into five_prime_utr part (bp)               50
Shortest intron into three_prime_utr part (bp)              47
```

</p>
</details>


