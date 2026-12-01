## Option 2. Graph-Based Pangenomics

- Document your work on a wiki as you go, using the best practices we've learned: every command you ran, where the inputs came from, and where your outputs live. Someone else should be able to reproduce your work from the wiki alone.
- Give the full path to every output file you are asked to produce.
- Finish with a written reflection (at least 150 words, no maximum) answering the questions for your track.

You are graded on your process, your evaluation of the results, and the quality of your reasoning.

| Category | Weight |
| --- | --- |
| Wiki documentation | 20% |
| Reproducible commands / scripts | 20% |
| Correct generation and presentation of results (stats, output file paths) | 25% |
| Reflection: depth and reasoning | 35% |

### Background:
Most North American ash trees (_Fraxinus_ spp.) are dioecious, meaning some trees are male, while other are female. Part of Zane's research has been identifying the portions of the genome that control sex. Interestingly, he has found that the same region controls sex, but that it has moved between several different chromosomes.

Your job is to evaluate whether the structure of this region has changed by comparing linear alignments of these genomic regions (using Persephone: https://persephonesoft.com/free-web-version-persephone/) versus a locus-level pangenome of this region.

***

### Part 1: Pangenome Graph Builder.

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/65dfb700-81ff-48b1-b21d-44b577f9dddd" />

1. Your first task is to download the PGGB container, which you will use to run PGGB.

2. Second, you will need to perform a parameter sweep using PGGB. PGGB allows you to tune many parameters that can drastically change the topology of the graph. Here are a few I'd like you to explore for this exam.
 
```
-s, --segment-length N      segment length for mapping [default: 5000]
-l, --block-length N        minimum block length filter for mapping [default: 5*segment-length]
-p, --map-pct-id PCT        percent identity for mapping/alignment [default: 90]
```

#### *Important Note* : For PGGB to generate stats for you, you must use following flags: `-S` and `-m`.

I encourage you to explore what other parameters do, and you are free to experiment with them as long as you explain for rationale for doing so in your reflection. You can find more information in the docs here: https://pggb.readthedocs.io/en/latest/rst/essential_parameters.html

3. The filepath to your locus FASTAs to assemble are here:

```
/lustre/isaac24/proj/UTK0505/test4_pangenome_data
```

You'll need to concatenate and index the files.
```
module load samtools

cat *fasta > pggb_input.fasta
samtools faidx pggb_input.fasta
```

4. Below, I have provided a loop that will allow you to easily perform a parameter sweep in a loop. However, you must read the docs or command-line parameters (hint: `pggb --help`) that are available to you. You may use the default parameters as one of your contrasts, which is where I recommend that you start. You can use the default values as a baseline for choosing biologically reasonable values.

*You must generate at least 6 assemblies (but more are fine) to contrast parameters (the region is small, so this should not take very long). This will allow you to evaluate trends in how your parameters influence the graph topology/structure.*

```
#!/bin/bash
#SBATCH --job-name=pggb
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate pggb

# This is necessary to avoid conflict between `which` commands.
unset -f which

## The follow three variable assignments show you how you create lists in bash.
# Percent Mapping Identity:
# Example: P=(25 27)
P=(<Param1> <Param2>)

# K-mer size
K=(<Param1> <Param2>)

# Segment Length
S=(<Param1> <Param2> <Param3>)

# Block Length
B=(<Param1> <Param2> <Param3>)

for p in ${P[@]}; do
        for k in ${K[@]}; do
                for s in ${S[@]}; do
                        for b in ${B[@]}; do
                                echo "Running with paramters: -p $p, -s $s, -k $k, -l $b"
                                singularity exec -e -B $PWD /lustre/isaac24/scratch/zsmith10/software/containers/pggb_0.7.4--h9ee0642_0.sif \
                                pggb \
                                        -i pggb_input.fasta \
                                        -o PGGB_OUT_p${p}_s${s}_k${k}_b${b} \
                                        -n 4 \
                                        -t 10 \
                                        -p $p \
                                        -s $s \
                                        -k $k \
                                        -l $b \
                                        -S \
                                        -m

                        done
                done
        done
done
```

***

### Part 2: Odgi

1. Once you have constructed your graphs, PGGB will give you several visualizations and statistics files. These most useful of these include:
* 1D Odgi Viz
* 2D Odgi Viz
* Multiqc of Graph Statistics

2. You will also need to download Bandage and visualize each of your GFAs, which will give you a structure similar to the 2D Odgi Viz, but allow you to interact with the graph. Take a screenshot of each GFA in Bandage or your 2D Odgi Viz and post them on your wiki with the accompanying parameters used to generate them.

3. Now, look at how your Odgi visualizations, Bandage graph topologies, and graph statistics and think about what is changing through your parameter sweeps. Take bullet point notes of your observations to use in your final reflection and report them on the wiki. There is no length requirement for your notes.

* Here are a few "seeds" to get you thinking:
1. Qualitatively, what do you notice about the structure of the graph?
2. Quantitatively, what happens to the number of basepairs, nodes, and edges present in the graph under different parameter scenarios?
3. Intuitively, what do you notice about graph complexity versus the amount of information contained in each graph.

***

### Part 3: Persephone

1. Now, you'll need to create an account on Persephone and visualize the alignments between the linear genome segments.

2. To load your assembly segments into Persephone, you will need to index them on ISAAC, then copy to your local desktop.

3. Load each assembly in Persephone and align them with Minimap2 (this is a built in feature available via the up arrow on each chromosome).

4. Document at least 3 structural variants and take notes on what you think they are (and why). Feel free to use bullet point format here as you will need to recapitulate this information in your reflection.

***

### Part 4: Reflection

* Minimum Length: 1 page, single-spaced

There are no wrong answers here. I want you to reflect on what the pangenome graphs are doing that linear references cannot. Here's some examples of things to reflect on, but feel free to answer all, some, or none of these reflection "seeds".

1. Pangenomes are sometimes advertised as a panacea for solving reference bias. But are they really? What do your parameter sweeps with PGGB tell you about complex kinds of variation, i.e., translocations between chromosomes.
2. What do you find confusing about pangenomes and the reference genomes used to build them?
3. In an ideal scenario, would a pangenome benefit your work? Why or why not?
4. Had you heard about pangenomes before this class? If so, how has your perspective on them shifted? What did you learn?
5. What do you find confusing about pangenomes? The field is young and rapidly evolving, so there are still many unsolved problems in this space (both technical and biological).
6. Given what you learned about haplotype-resolved genomes, does it matter if you use haplotype-resolved (2 phased haplotypes) or primary (unphased, single-haplotype assemblies) for building a pangenome? Why or why not?

***
