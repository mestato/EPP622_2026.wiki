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