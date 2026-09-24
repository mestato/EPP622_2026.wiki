## Module 2.4: Understanding variation

### How do we filter SNPs?

1. First, let's build a new conda environment:
```
conda create -n variant_qc -c bioconda bcftools matplotlib scipy pandas polars
```

2. Second, let's plot the variant statistics distributions from our VCF files to assess quality. Claude and I prepared a python script that should plot the distributions of your data for you. The script should auto-detect and produce PNG plots and statistics in TSV format for each VCF in your current directory. I have only validated this on gzipped VCFs.

You do NOT need to run this, but if you wanted to, you would do the following.
```
cd /lustre/isaac/proj/UTK0505/module2_data/<YOUR_GROUP>_results>
cp /lustre/isaac24/proj/UTK0505/module2_data/scripts/plot_VCF_stats.py .
python3 plot_VCF_stats.py
```

3. Your plots should look similar to the following (click the dropdowns to view the huge images) or look at the outputs for your specific group (raw and filtered) at the following filepath.
```
# Your plots are here:
/lustre/isaac24/proj/UTK0505/module2_data/variant_qc
```

<details><summary> Site-level Metrics: </summary>
<p>

<img width="1200" height="4200" alt="site_metric_distributions" src="https://github.com/user-attachments/assets/8df95b62-ef7b-4a93-9ba7-1356fb791138" />

</details>
</p>

<details><summary> Sample-level Metrics: </summary>
<p>
<img width="1200" height="1800" alt="sample_metric_distributions" src="https://github.com/user-attachments/assets/b8150e44-7597-4503-ab16-a5e24fb7916e" />

</details>
</p>

5. Okay, now that we can see our variants, choosing filtering cut-offs becomes simple and obvious. Just kidding.
* Here's an example of the raw depth of a few WGS samples.
<img width="962" height="270" alt="image" src="https://github.com/user-attachments/assets/25940abb-2f00-4837-8041-7fb87acdb175" />

* Here, the blue curve represents low-coverage variants, which could also be sequencing errors (because the sequencing of this dataset is very deep). 
<img width="962" height="270" alt="image" src="https://github.com/user-attachments/assets/30989024-2536-409a-8539-f180ee441957" />

* If we filter out variants with less than ~10 depth at the sample level, we would expect our distribution to look a bit more like this:
<img width="962" height="270" alt="image" src="https://github.com/user-attachments/assets/17b5766c-d958-4df3-9a88-a73f0bf8e927" />



***

### JBrowse2: Visualizing alignments and variant calls

### 1. Clean SNPs and Indels
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/c75c365d-23ae-4d81-88f2-0b60db0ce4c0" />


### 2. Spurious SNPs from misalignments.
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/7649e892-c822-4c1f-8e3a-8166cba8f75b" />


### 3. Repeat region - MAPQ 0 reads, spurious calls?
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/0bd4c13d-63ae-4d10-bd46-6220d2d890da" />


### 4. Strand bias - Alt allele on one strand only


### 5. Homopolymer - Length-variable indel calls
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/38a841a2-6426-43de-ae0e-5fba6b8ab853" />


### 6. Soft-clipping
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
