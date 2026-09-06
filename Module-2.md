### Module 2 Grading
This module will last for 7 class periods. The grading will be as follows:
* 80% Project-based test
* 20% In class discussion participation (2)


### Class 8. Thursday September 10th
* Slides: [Illumina](https://docs.google.com/presentation/d/1S5GJzaaS65G5RWMzNNvhSuGlTpnvqSnMkpBdJDqSKm4/edit?slide=id.g3fa3b18abef_0_697#slide=id.g3fa3b18abef_0_697) - Short Read Platforms, Fastq Format, Error Profiles, Intro to lab data
* Lab: [[Module 2.1 - project set up, conda, fastqc, multiqc]]
* Homework: Ask an AI assistant of your choice to write you a complete short-read SNP calling pipeline for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF. Do not edit it. Do not run it. Submit the raw output verbatim, plus a note recording which model you used, the exact prompt, and the date.


### Class 9. Tuesday September 15th
* Slides: Read trimming and mapping
* Slides: File formats (sam/bam/cram, fasta/fastq), read error profiles, data
  * FLAG — decode a few by hand (samtools flags)
  * MAPQ 0 — what it means, why multi-mapping reads matter for SNP calling
  * Read groups (@RG) — sample identity travels in the BAM header, not the filename
* Lab: [[Module 2.2 - fastp, bwa mem, samtools]]
* Reading
  * Danecek 2021 [Twelve years of SAMtools and BCFtools](https://academic.oup.com/gigascience/article/10/2/giab008/6137722)
  * Li H 2014. [Toward better understanding of artifacts in variant calling from high-coverage sequencing data.](https://doi.org/10.1093/bioinformatics/btu356)  

### Class 10. Thursday September 17th
* Discussion: 
* Slides: File formats (vcf/bcf), INFO vs. FORMAT — site-level vs. sample-level.
* Lab: [[Module 2.3 bcftools, vcf filtering]]
* Homework:
  * Download Jbrowse2: https://jbrowse.org/jb2/download/
  * Download IGV: https://igv.org/doc/desktop/#DownloadPage/

### Class 11. Tuesday September 22nd
* Slides
* Lab: [[Module 2.4 IGV, JBrowse, snpeff]]
* Try to find
  * Clean SNP - Consistent alt allele, balanced strands, good MAPQ
  * Indel-adjacent misalignment - Ragged pileup of "SNPs" beside an indel
  * Repeat region - MAPQ 0 reads, spurious calls?
  * Strand bias - Alt allele on one strand only
  * Homopolymer - Length-variable indel calls


* HW Readings - put the class into groups of similar projects and get them to work on an experimental design paper or two? Run small discussion groups with a final report out on thursday?

### Class 12. Thursday September 24th
* Discussion
* Lab: [[Module 2.5 combine across vcfs, visualization]]
* Assign test

### Class 13. Tuesday September 29th
Finish any labs we didn't make it through, start Module 2 test help in class

### Class 14. Thursday October 1st
Module 2 test help in class



