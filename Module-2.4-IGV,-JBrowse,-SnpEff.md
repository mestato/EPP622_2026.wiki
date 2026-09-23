## Module 2.4: Understanding variation

### IGV: Integrative Genomics Viewer
***
1. Clean SNP - Consistent alt allele, balanced strands, good MAPQ


2. Indel-adjacent misalignment - Ragged pileup of "SNPs" beside an indel

***

### JBrowse2: Another Genomics Viewer

1. Repeat region - MAPQ 0 reads, spurious calls?


2. Strand bias - Alt allele on one strand only


3. Homopolymer - Length-variable indel calls

4. Soft-clipping
<img width="1200" height="1000" alt="image" src="https://github.com/user-attachments/assets/50e1877d-d1c8-41fc-871b-ee57cd6a7d94" />


***

### SnpEff: Structurally annotating your variants

1. Variants are not created equal. 
  * Variation in non-coding regions (e.g., introns and intergenic regions) is useful for population structure, kinship estimation, molecular dating, etc.
  * Variation in regulatory and coding regions (e.g., regulatory elements and exons) can help us predict impacts on function (sometimes).
  * Variation in transposable elements is often difficult and unreliable using short-read data (i.e., Illumina). 

2. Let's install SnpEff (short for: "SNP Effect") to annotate where our variants occur. 
```
conda create -n snpeff -c bioconda snpeff
```

3.


***
