## 01. SnpEff: Structurally annotating your variants

1. Variants are not created equal. 
  * Variation in non-coding regions (e.g., introns and intergenic regions) is useful for population structure, kinship estimation, molecular dating, etc.
  * Variation in regulatory and coding regions (e.g., regulatory elements and exons) can help us predict impacts on function (sometimes).
  * Variation in transposable elements is often difficult and unreliable using short-read data (i.e., Illumina). 

2. Let's install SnpEff (short for: "SNP Effect") to annotate where our variants occur. 
```
conda create -n snpeff -c snpeff
```

3. Next, we need to set up the directory structure expected by snpEff and copy over our reference files.
```
mkdir -p data data/Fraxinus_pennsylvanica_PE-57
cp /lustre/isaac24/proj/UTK0505/module2_data/reference_genome/Fraxinus_pennsylvanica_PE-57.fasta data/Fraxinus_pennsylvanica_PE-57/sequences.fa
cp /lustre/isaac24/proj/UTK0505/module2_data/reference_genome/Fraxinus_pennsylvanica_PE-57.gff3 data/Fraxinus_pennsylvanica_PE-57/genes.gff
```

4. To build the database, we need to create a `snpEff.config` file. We can accomplish this by opening our text editor and copying the following text into the file. It *must* be named `snpEff.config`.
```
# snpEff Config

data.dir = ./data/
Fraxinus_pennsylvanica_PE-57.genome : Fraxinus_pennsylvanica_PE-57
```

5. Now, we can build our snpEff database.
```
# Run snpEff database build
# Note: -noCheckProtein and -noCheckCds should be used with caution in actual data analysis.
# It is preferable to include a CDS and protein file, so exon boundaries can be verified.
snpEff build \
        -c ${PWD}/snpEff.config \
        -gff3 \
        -v Fraxinus_pennsylvanica_PE-57 \
        -noCheckProtein \
        -noCheckCds
```

6. Finally, we can annotate our VCF with our structural gene annotations and relevant amino acid changes induced by our SNPs.
```
# Now, annotate the VCF using your database.
snpEff \
        Fraxinus_pennsylvanica_PE-57 \
        <YOUR_GROUP>.filteredMQ40DP10.vcf.gz \
        > <YOUR_GROUP>.filteredMQ40DP10_annotated.vcf.gz
```

7. Now, let's do a quick sanity check to look at a variant within a genic region.
```
zgrep -v 'intergenic' group1.filteredMQ40DP10_annotated.vcf.gz | head -n 80 | tail -n 1
```
Syntax explanation:
`grep` - lets you search for strings in a file.
`zgrep` - lets you search for strings in a *gzipped* file.
`-v` - this flag searches for rows NOT matching the search pattern.

8. snpEff also produces a nice HTML report that you can view here:
[snpEff_summary.html](https://github.com/user-attachments/files/32749945/snpEff_summary.html)

***

## 02. Combine VCFs

Sometimes, you will sequence additional samples for a project. In that case, you may find you want to only call SNPs on the new individuals and merge those calls with the previous VCF. Typically, I would suggest recalling all of your SNPs together to reduce batch effects from false monomorphic loci--loci that vary in the population, but not in the samples you are calling variants on.

As a caveat, the 5 sample sets (one per group) have too few samples to robustly combine between runs. The more samples you have in a run, the more accurately you can detect variation across a population, and the lower the chance that you will have false negative SNP errors (site where variation occurs, but the variant caller did not capture it due to insufficient individuals, read coverage, or read depth).

Merging VCFs after filtering is also typically a very bad idea because you can introduce additional filtering batch effects. For some genotyping methods--particularly GATK which performs a Bayesian joint-genotyping procedure across all samples--it is advisable to recall SNPs on your entire cohort as you add new samples, *not* merge VCFs.

TL;DR: Merge VCFs with the utmost caution. Caveat emptor.

1. First, make sure you're in your conda environment!
```
conda activate snps
```

2. Let's grab the *raw* VCFs from all 5 groups.
```
ln -s /lustre/isaac24/proj/UTK0505/module2_data/group?_results/04_bcftools/*.raw.vcf.gz* .
```

2. Now, we need to index them with bcftools, which we can do with the following in-line loop. Note that there is NO semicolon after do! By echoing the file name in our loop, we can track the loop's progress.
```
for VCF in *vcf.gz; do echo $VCF; bcftools index $VCF; done
```

3. To merge these VCFs, we'll also use bcftools.
```
bcftools merge -m both -Oz -o merged.vcf.gz *.raw.vcf.gz
```
* `-m both` makes sure to merge any variants (SNPs or indels) into a single locus at each position.
* `-Oz` ensures the output is gzipped.
* `-o` specifies your outfile name.

4. Next, we would filter all of the samples in the merged VCF.
```
bcftools filter -i 'type="snp" && QUAL>=40 && FORMAT/DP>=10 && F_MISSING>=0.90' merged.vcf.gz > merged.QUAL40-DP10-FM90.vcf.gz
```

5. To finish up, you should always index your VCFs!
```
bcftools index merged.vcf.gz
```

6. Now, let's look at our VCF to see the perils of merging. We'll use `less`, so we can interactively scroll through without loading the entire file into memory _and_ not have to `gunzip` the VCF.
```
less merged.QUAL40-DP10-FM90.vcf.gz
```
* Image Example: Notice how the presence/absence of called alleles conspicuously tend to come in presence-absence blocks of 10 individuals (the number of individuals we had in each original VCF?)
<img width="2000" height="600" alt="image" src="https://github.com/user-attachments/assets/6845f9e0-fabf-462f-8fe1-4a0ea824544c" />


***

## 03. SNP Ordination

Slides: https://docs.google.com/presentation/d/10CeNgG8AQG81MJdBoaLDNawafleOTdqpWTqCmpP0FDI/edit?slide=id.p#slide=id.p

1. Time to make a conda environment! This will create the environment and install all dependencies in one step. This might take a few minutes...
```
conda create -n pca scikit-allel scikit-learn matplotlib numpy pandas
```

2. Link over your VCF from your group's directories. Replace <YOUR_GROUP> with your group. :)
```
ln -s /lustre/isaac24/proj/UTK0505/module2_data/<YOUR_GROUP>_results/04_bcftools/*.vcf.gz* .
```

3. 

