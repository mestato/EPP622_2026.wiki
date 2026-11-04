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
Complete. Great job, everyone! See module 1 course information here:  [[Module 1]] 

## Module 2: Short Read Variation 9/10-10/1
Complete. Great job, everyone! See module 2 course information here:  [[Module 2]] 


## Module 3: Long Read Assembly and Structural Variation 10/15-11/5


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
* Lecture: [Slides](https://docs.google.com/presentation/d/1SVJyf98SWTGMpM1VBrB1UJrgn54NT4N_ZJE9lvQAJbg/edit?slide=id.h1674402cf896723d_1_580#slide=id.h1674402cf896723d_1_580)
* Lab: [Genome Assembly](https://github.com/mestato/EPP622_2026/wiki/Genome-Assembly)
* Homework Readings: Pick 1 to help inform your introduction to manual scaffolding on Thursday. We won't do a group discussion this week, but you'll have a fun mini-assignment to turn based on small-group discussions on 3D genomics. **Note: Some of these papers are pretty tough, but very cool. Do NOT get caught up feeling like you need to understand everything. These papers are meant to demonstrate the field of 3D genomics. Just focus on some of the key takeaways, and feel free to use AI to help you summarize and digest your paper.**
  * Plants (easy read): [Deciphering the 3D structures of plant genomes: building blocks of hierarchically organized chromatin domains](https://academic.oup.com/jxb/article/77/1/134/8138202)
  * Fungi (tough read): [Folding Features and Dynamics of 3D Genome Architecture in Plant Fungal Pathogens](https://journals.asm.org/doi/10.1128/spectrum.02608-22)
  * Vertebrates (tough read): [Reconstruct high-resolution 3D genome structures for diverse cell-types using FLAMINGO
](https://www.nature.com/articles/s41467-022-30270-2) 
  * Prokaryotes (intermediate-level read): [Transcription of Bacterial Chromatin](https://www.sciencedirect.com/science/article/pii/S0022283619303250?casa_token=c5rrETeGKssAAAAA:Ni-eNMu1X2EnSJZ1Ls-LnEUD3yNvNCl4cKzChq_cOeiOjUJeAg6dt33K3q6CyF06LMSCfzsaXg) 

### Class 21. Thursday October 29th
* **Download Juicebox before class**: [JuiceboxGUI](https://github.com/aidenlab/Juicebox/wiki/Download)
* Slides: [Assembly Scaffolding](https://docs.google.com/presentation/d/15HuC_MS7l0iRfeP2LZW2MHpAD78YH8KkAu2ZcbXhBl8/edit?slide=id.h78e09446c4df25a8_0_106#slide=id.h78e09446c4df25a8_0_106)
* Lab: [Genome Scaffolding](https://github.com/mestato/EPP622_2026/wiki/Assembly-Scaffolding)
* Discussion: Form small groups of 2-3 people. The paper you read is irrelevant. You will work together to explore scaffolding a diploid genome.
  * For discussion credit: Email Meg and I (mstaton1@utk.edu & zsmith10@vols.utk.edu) brief answers the following questions (1-2 sentence maximum per question). Feel free to answer questions solo or jointly with your group, just make sure to CC & list your other group members in the email if you choose to submit as a group.
    1. Upload a screenshot of a structural variant in your Hi-C contact maps.
    2. Tell me what kind of structural variant it is. How do you know? 
    3. Tell me one thing you learned (or thought was cool) from your paper.

### NO CLASS. Tuesday November 3rd
* Go vote!
* Background Reading for Thursday: https://www.nature.com/articles/s41592-025-02939-1

### Class 21. Thursday November 5th
* Lab: Finish [Genome Scaffolding](https://github.com/mestato/EPP622_2026/wiki/Assembly-Scaffolding)
* Lab: [Genome Annotation](https://github.com/mestato/EPP622_2026/wiki/Genome-Annotation)
* Slides: [Genome Annotation](https://docs.google.com/presentation/d/1n2K6SGwsRf-UWo9KA9J5UWJ1XInxVOusTjNDv75WMAE/edit?slide=id.h24646420169c0f54_1_120#slide=id.h24646420169c0f54_1_120)
* Zoom Link for Class:
```
link: https://tennessee.zoom.us/j/3310011260
passcode: fraxinus
```

### Class 22. Tuesday November 10th
* [[Test 3]] in class help

## Module 4: Choose your own adventure 11/5-12/1

Pangenomes or RNASeq or other???


