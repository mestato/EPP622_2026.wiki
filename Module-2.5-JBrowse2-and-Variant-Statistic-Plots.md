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

1. Make sure you've installed JBrowse2: https://jbrowse.org/jb2/download/

2. If you want to follow along with the in-class demonstration, feel free to download the following zip file.
[[Demo Files](https://drive.google.com/file/d/17pScn8hZBk-zAQpanqqZQlkevDVi-hkq/view?usp=sharing)]

3. We are going to load the following files into JBrowse2:
* The reference genome (FASTA)
* The reference genome gene annotation (GFF3)
* The reference genome transposable element (TE) annotation (This GFF has HiTE in the name).
* A BAM file for Chromosome 17 (BAM)
* A VCF of variant calls (VCF)

Important note: These files should *all* be indexed. However, if you forget, JBrowse2 can index most files for you. 

4. In the *File* dropdown in the top left corner, we can see the menu to add our files. The default options for most of your files are fine and don't require tweaking.
<img width="237" height="311" alt="image" src="https://github.com/user-attachments/assets/841bd645-072d-4332-898e-064e77b921fc" />

5. For example, under 'Open Assembly...' There will be a dropdown to upload the main file, as well as a place to upload the index. You want to upload local files (the 'File' option), not files from a URL (the 'URL' option).
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/ad35804e-9a3a-4d4d-ac07-0e359bbecdbd" />

6. All other files are loaded with 'Open Tracks...'.  You want to upload local files (the 'File' option), not files from a URL (the 'URL' option).
<img width="300" height="500" alt="image" src="https://github.com/user-attachments/assets/68373697-4ea7-48af-8963-5c5a3cdccf14" />

### Examples of Variant Features in JBrowse2.

1. Clean SNPs and Indels: **Chr17:17,554,137-17554783**
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/c75c365d-23ae-4d81-88f2-0b60db0ce4c0" />

2. Spurious SNPs from misalignments. **Chr17:17,132,511-17,132,778**
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/7649e892-c822-4c1f-8e3a-8166cba8f75b" />

3. Repeat region - MAPQ 0 reads, spurious calls? **Chr17:18,387,728-18,393,197**
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/0bd4c13d-63ae-4d10-bd46-6220d2d890da" />

4. Homopolymer - Length-variable indel calls. **Chr17:16,083,542-16,083,608**
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/38a841a2-6426-43de-ae0e-5fba6b8ab853" />

5. Soft-clipping. **Chr17:17,554,270-17,554,536**
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/50e1877d-d1c8-41fc-871b-ee57cd6a7d94" />

6. Strand Bias - Alt allele on one strand only. **Chr17:13,419,374-13,419,651**
<img width="1200" height="400" alt="image" src="https://github.com/user-attachments/assets/881b0a74-5baf-4522-b6d5-c457a9fe726d" />



***

