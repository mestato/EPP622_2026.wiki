[Syllabus](https://docs.google.com/document/d/1u06zL_ArBSqrTxtFNiT8alLD2m0OXWye/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true)

[Recordings on Canvas](https://utk.instructure.com/courses/263943/external_tools/13539)

[[Meet Your Classmates]]

<details><summary> <h2> <u>Login Options</u></h2> </font></summary>
<p>

**Before logging on**
* If off campus - Download the [VPN](https://utk.teamdynamix.com/TDClient/2277/OIT-Portal/KB/Article/130338/Virtual-Private-Network-VPN-User-Guide)
* Connect

**Option 1: Terminal Application**
* Open a terminal with one of these:
  * Mac: Terminal (native, usually found in Applications -> Utilities) or [iTerm2](https://iterm2.com/)
  * Mac or Windows: [mobaxterm](https://mobaxterm.mobatek.net/) - Use portable edition
  * Mac or Windows: [Visual Studio Code](https://code.visualstudio.com/)
* Log into sphinx or isaac head node:
```
ssh username@sphinx.ag.utk.edu
```
or
```
ssh username@login.isaac.utk.edu
```

**Option 2 (Later): ISAAC On Demand**
* Navigate in your web browser to [login.isaac.utk.edu](login.isaac.utk.edu)
* Click on Clusters -> ISAAC Shell Access

</details>
</p>

## Module 1: Command Line Mastery 8/18-9/8
Complete. Great job, everyone! See course information here:  [[Module 1]] 

## Module 2: Short Read Variation 9/10-10/1

### Module 2 Grading
This module will last for 7 class periods. The grading will be as follows:
* 80% Project-based test
* 20% In class discussion participation (2)

<img width="1000" height="562" alt="SNPCallingPipelineOverview" src="https://github.com/user-attachments/assets/6e359f2b-0114-49b7-bd6e-d48c6ffb41f6" />


### Class 8. Thursday September 10th
* [Illumina Slides](https://docs.google.com/presentation/d/1S5GJzaaS65G5RWMzNNvhSuGlTpnvqSnMkpBdJDqSKm4/) - Short Read Platforms, Fastq Format, Error Profiles, Intro to lab data
* Lab: [[Module 2.1 - project set up, conda, fastqc, multiqc]]
* Homework: Ask an AI assistant of your choice to write you a complete short-read SNP calling pipeline for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF. Do not edit it. Do not run it. Submit the raw output verbatim, plus a note recording which model you used, the exact prompt, and the date. Points for doing this are part of your final test.


### Class 9. Tuesday September 15th
* Lab: Start on software download so it can run while we talk about read mapping
  * [[Module 2.1 - project set up, conda, fastqc, multiqc]]
* Slides: [Read mapping and SAM/BAM/CRAM](https://docs.google.com/presentation/d/1GMLGV-HGuYbOM11w1z5iSN_g5NJv0cF_/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true)
* Reading
  * Nielson 2013 [Genotype and SNP calling from next-generation sequencing data](https://pmc.ncbi.nlm.nih.gov/articles/PMC3593722/) - this is for discussion
  * Danecek 2021 [Twelve years of SAMtools and BCFtools](https://academic.oup.com/gigascience/article/10/2/giab008/6137722) - this is a good reference, not needed for discussion


### Class 10. Thursday September 17th
* Discussion: [[Day 10 discussion seeds]]
* Lab: [[Module 2.2 - fastp]]
  * [[Module 2.3 - bwa-mem2]]


### Class 11. Tuesday September 22nd
* Slides: [File formats (vcf/bcf)](https://docs.google.com/presentation/d/18EJ736tVYaLPCuvPcEHAZCiqQepDas50xiOPcn1FCq0/edit?usp=sharing)
* Lab: [[Module 2.4 bcftools and vcf filtering]]
* Optional: [[Fix conda speed issue (hopefully)]]
* Homework:
  * Download Jbrowse2: https://jbrowse.org/jb2/download/
  * Download IGV: https://igv.org/doc/desktop/#DownloadPage/
* Reading for all: Li H 2014. [Toward better understanding of artifacts in variant calling from high-coverage sequencing data.](https://doi.org/10.1093/bioinformatics/btu356)  - not going to be discussed, but interesting for understanding when and why snp calling fails
* HW Readings: Select the article most relevant to your area of study and be ready to discuss on Thursday with peers who selected the same paper. Each group will report on the most important points to the rest of the class.
  * Marees et al., 2018: [A tutorial on conducting genome-wide association studies: Quality control and statistical analysis
](https://pmc.ncbi.nlm.nih.gov/articles/PMC6001694/)
  * Hoban et al., 2016: [Finding the Genomic Basis of Local Adaptation:  Pitfalls, Practical Solutions, and  Future Directions](https://pmc.ncbi.nlm.nih.gov/articles/PMC5457800/)
  * Leache and Oakes, 2017: [The Utility of Single Nucleotide Polymorphism (SNP) Data in Phylogenetics
](https://www.annualreviews.org/content/journals/10.1146/annurev-ecolsys-110316-022645)
  * Sun & Li 2026: [Advances in haplotype phasing and genotype imputation](https://www.nature.com/articles/s41576-025-00895-2)
* Discussion Seeds:
  1. What is the key insight you took away from this paper? 
  2. Are there any areas you wish the authors had expanded further that left you with additional questions?
  3. Was there anything you didn't understand about this paper that we can clarify as a class?
  4. Share a bit about your own project with your group. Did you learn anything that you can apply to your own work, either technically or conceptually?

### Class 12. Thursday September 24th
* [[Test 2 Description]]
* Discussion
* Slides: [VCF Filtering (Continued)](https://docs.google.com/presentation/d/1eWSGH9koLfNONq6bh5np5Q322CWyVtGEs_swAPzErtc/edit?slide=id.p#slide=id.p)
* Lab: [[Module 2.5 JBrowse2 and Variant Statistic Plots]]

* Try to find
  * Clean SNP - Consistent alt allele, balanced strands, good MAPQ
  * Indel-adjacent misalignment - Ragged pileup of "SNPs" beside an indel
  * Repeat region - MAPQ 0 reads, spurious calls?
  * Strand bias - Alt allele on one strand only
  * Homopolymer - Length-variable indel calls

### Class 13. Tuesday September 29th
* Slides: https://docs.google.com/presentation/d/10CeNgG8AQG81MJdBoaLDNawafleOTdqpWTqCmpP0FDI/edit?slide=id.p#slide=id.p
* Lab: [Module 2.6 SnpEff, SNP Ordination, and Combining VCFs](https://github.com/mestato/EPP622_2026/wiki/Module-2.6-SnpEff,-Combining-VCFs,-and-SNP-Ordination)
* Assign test - see below

### Class 14. Thursday October 1st
Test 2 help in class

### Class 15. Thursday October 8th
Test 2 help in class

### Test 2
  * Test 2 Explanation & Rubric: [[Test 2: A celebration of your new SNP calling expertise]]
  * Test 2 Template to Copy into your own GitHub Repo: [Test 2 Wiki template raw](https://github.com/mestato/EPP622_2026/blob/main/wiki_template.txt)
  * Example of Rendered Test 2 Template: [[Test 2 Wiki template rendered]]
  * October 13th -  Optional deadline to turn in work for Steps 1-6, from fastqc to evaluating your SNP sets against the ground truth set. Zane and I will help you figure out if you have any issues to fix prior to writing the reports.
  * October 20th - Final due date


## Module 3: Long Read Assembly and Structural Variation 10/15-11/5

[[ISAAC topic request list]]

### Module 3 Grading
This module will last for 7 class periods. The grading will be as follows:
* 60% Project-based test
* 40% In class discussion participation (4)

### Class 16. Tuesday October 13th
* [[ISAAC intro]] - scaling up!
* Guest speaker Dr. Ryan Kuster.
* HW Readings:
  * Marx 2023 [Method of the year: long-read sequencing](https://www.nature.com/articles/s41592-022-01730-w)
  * Mahmoud 2025 [A Hitchhiker's Guide to long-read genomic analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12047252/)

### Class 17. Thursday October 15th
* Discussion - [[Discussion prompts for long read sequencing overview papers]]
* Lab - [[Long Read QC and mapping - with slurm!]]

### Class 18. Tuesday October 20th
* Lecture - [SV Slides](https://docs.google.com/presentation/d/1Iu3nIsmz1qJ-jJZHhDSf80H0m_dhF-ktWJZbigXFP4Y/edit?usp=sharing)
  * Benchmarking papers mentioned in lecture: [Liu 2024](https://link.springer.com/article/10.1186/s13059-024-03324-5#Sec2)-human,[Zhang 2026](https://link.springer.com/article/10.1186/s13059-026-04300-x)-plants
  * CuteSV papers: [Jiang 2020](https://pubmed.ncbi.nlm.nih.gov/35751813/), [Jiang 2025](https://link.springer.com/article/10.1186/s13059-025-03642-2)
* [Great infographic from the Broad using a sweater as an analogy for SV categories](https://www.broadinstitute.org/visuals/explainer-structural-variation)
* Lab - [[Long Read SV calling and JBrowse viewing]]
* Papers - **pick one**. We will get in groups by paper. Come prepared to discus how the methods accomplish SV detection and how SV data is used for biological inference
  * Yano et al (2025) [The genomic landscape of gene-level structural variations in Japanese and global soybean Glycine max cultivars](https://www.nature.com/articles/s41588-025-02113-5) Nature Genetics
  * Weissensteiner et al. (2020) [Discovery and population genomics of structural variation in a songbird genus](https://www.nature.com/articles/s41467-020-17195-4)
  * Schloissnig et al. (2025) [Structural variation in 1,019 diverse humans based on long-read sequencing](https://www.nature.com/articles/s41586-025-09290-7) Nature.
  * Worakitchanon et al. (2024) [Comprehensive analysis of Mycobacterium tuberculosis genomes reveals genetic variations in bacterial virulence](https://www.cell.com/cell-host-microbe/fulltext/S1931-3128(24)00362-7) Cell Host & Microbe

### Class 19. Thursday October 22nd
* Discussion - for the paper you selected:
  * How do the methods accomplish SV detection? How are they similar or different to what we saw in lab? 
  * How was QC and filtering handled? Was it discussed in the paper?
  * How was the SV data is used for biological inference?
  * Any other important "take homes" worth sharing/remembering
  * Any points of skepticism or concern?
* Lab - [[SVs impacting genes]]

### Class 20. Tuesday October 27th
* Lecture
* Lab

### Class 21. Thursday October 29th
* Discussion
* Lab

### NO CLASS. Tuesday November 3rd
* Go vote!

### Class 21. Thursday November 5th
* Discussion
* Lab

### Class 22. Tuesday November 10th
* TEST 3 in class help


## Module 4: Choose your own adventure 11/5-12/1

Pangenomes or RNASeq or other???


