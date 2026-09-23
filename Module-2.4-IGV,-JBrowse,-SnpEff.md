## Module 2.4: Understanding variation

### How do we filter SNPs?

1. First, let's build a new conda environment:
```
conda create -n variant_qc -c bioconda bcftools matplotlib scipy pandas polars
```

2. Second, let's plot the statistics of our VCF files, so we can see the variant statistics distributions from our VCF files.
[plot_VCF_stats.txt](https://github.com/user-attachments/files/32576483/plot_VCF_stats.txt)


3.
```

```

***

### Visualizing alignments and variant calls

### JBrowse2: Another Genomics Viewer

1. Clean SNPs and Indels
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/c75c365d-23ae-4d81-88f2-0b60db0ce4c0" />


2. Spurious SNPs from misalignments.


1. Repeat region - MAPQ 0 reads, spurious calls?
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/0bd4c13d-63ae-4d10-bd46-6220d2d890da" />


2. Strand bias - Alt allele on one strand only


3. Homopolymer - Length-variable indel calls

4. Soft-clipping
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/50e1877d-d1c8-41fc-871b-ee57cd6a7d94" />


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
