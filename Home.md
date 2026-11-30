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
Complete! Great job all. See module 3 course information here: [[Module 3]]


## Module 4: Choose your own adventure 11/5-12/1, Part I

### November 17:
1. RNAseq (ANR124)
    * Conda install: `conda create -n rnaseq multiqc fastqc star`
    * Intro to RNASeq: [Slides](https://docs.google.com/presentation/d/1tY4RNnrFC92qf-BVxtRKnKnKguSp3QC7Rd6gq5HiWYc/edit?slide=id.p#slide=id.p), [Video from 1:40:50-2:22:00](https://drive.google.com/file/d/1HWB4QwCplBMojuMuhsLMirsgJJJDLD6K/view) (41 minutes)
    * Introduce Dataset: [Slides](https://docs.google.com/presentation/d/14jCNBCDJJ3d6jyXV3c0X8YDpHIQnovUX8Kx3S5NQzrU/edit?slide=id.g2e2b56fcdc2_0_0#slide=id.g2e2b56fcdc2_0_0), [Video from 17:20-34:30](https://drive.google.com/file/d/1yAEPejEOJxl43M3ythprP-FTwdezBun4/view) (17 min)
    * Check out Data: `/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/`
    * **QC lab: Meg's Version [[RNA QC]]**, [Ryan's Version](https://github.com/ryandkuster/EPP_575_RNA_26/wiki/Lab-02%3A-QC) (20 min)
    * All materials from Ryan available here: [Option 1](https://github.com/mestato/EPP622_2026/wiki/Option-1)

2. Pangenomes (ANR328)
    * Background and Data Introduction: [Slides](https://docs.google.com/presentation/d/1LUE07GtlfUQvZLAfHTiM9Gs9G-YJvmB69KCUAA16Mes/edit?slide=id.h50f18b47b8c28ca8_0_997#slide=id.h50f18b47b8c28ca8_0_997)
    * Lab: [Persephone](https://web.persephonesoft.com/)

### November 19:
1. RNAseq (ANR124)
    * Read mapping with STAR: [Slides](https://docs.google.com/presentation/d/19aqdEBygntbZFOU3Ft306cSSAp4e-LklC0EN4GhKFuE/edit?slide=id.p#slide=id.p), [Video from 1:42:12 to 1:45:40](https://drive.google.com/file/d/1yAEPejEOJxl43M3ythprP-FTwdezBun4/view) (4 min)
    * Counting Reads: [Slides](https://docs.google.com/presentation/d/10fo_MchPHSZyE_ApC4UcF1KwRNaJhP94exMxabdQvA0/edit?slide=id.p#slide=id.p) , [Video from 9:50 to 27:10](https://drive.google.com/file/d/1r12pJNJDdLpVBZBnZCgDRk6wRyIdCGqA/view) (18 min)
    * **Lab: Meg's version [[STAR and Counting Reads]]**, [STAR from Ryan](https://github.com/ryandkuster/EPP_575_RNA_26/wiki/Lab-03%3A-Mapping-with-STAR) and [Counting Reads from Ryan](https://github.com/ryandkuster/EPP_575_RNA_26/wiki/Lab-05%3A-Read-Counting)
    * Bonus content if time: Pseudoalignment: [Slides](https://docs.google.com/presentation/d/1YbKzIx3Uq613OEh6cOtk4VkwfN7m7vBMWcutVEweTAM/edit?slide=id.g2744a1f7ac4_0_78#slide=id.g2744a1f7ac4_0_78), [Video](https://drive.google.com/file/d/1E4fvMLiTXtGE2Gdq_dWC7Syu9xVpMF0Q/view) from 29:30 to 40:30 (11 minutes)
    * All materials from Ryan available here: [Option 1](https://github.com/mestato/EPP622_2026/wiki/Option-1)

2. Pangenomes (ANR328)
    * Paper for Thursday: [A Gentle Introduction to Pangenomics - Matthews et al., 2024](https://academic.oup.com/bib/article/25/6/bbae588/7902219?login=false)
    * Lab: [Test 4, Option 2](https://github.com/mestato/EPP622_2026/wiki/Option-2)

### November 24:
1. RNAseq (ANR124)
    * DESeq2: [Slides](https://docs.google.com/presentation/d/1aYvJbZr-z0263aOiSDY2E5xdMcaU1T7OIzPKzahH64k/edit?slide=id.p#slide=id.p), [Video](https://drive.google.com/file/d/1r12pJNJDdLpVBZBnZCgDRk6wRyIdCGqA/view) from 43:30-1:13:00 (30 minutes)
    * **[[DESeq2 Lab]] Meg's Version** and [Ryan's version](https://github.com/ryandkuster/EPP_575_RNA_26/wiki/Lab-06%3A-DESeq2)
    * All materials from Ryan available here: [Option 1](https://github.com/mestato/EPP622_2026/wiki/Option-1)

2. Pangenomes (ANR328)
    * Content: [Odgi](https://odgi.readthedocs.io/en/latest/rst/tutorials/exploratory_analysis.html) 
    * Lab (more hands-on time with PGGB): [Test 4, Option 2](https://github.com/mestato/EPP622_2026/wiki/Option-2)


### November 26:

 🦃 Thanksgiving, No class.
```
           .-"""""""-.
            {      _____}---. .-.
           {      /          (  o\        Gobble, gobble, y'all.
          {      /            \ \V
          {     |             _\ \.
           {    |            / '-' \    
            {___\   /\______/    __/     
                 ~~/   /    /____//
                   '--'\___/ \___/
                           '\_ \_
                             /\ /\
```
### December 1:
1. RNAseq (ANR124)
    * [Gene Ontology Video](https://drive.google.com/file/d/1r12pJNJDdLpVBZBnZCgDRk6wRyIdCGqA/view), from 2:14:00-2:19:40
    * [Gene Ontology Slides](https://docs.google.com/presentation/d/124h82WkzUSPc2aVWddZR_8SbTT3CQo1M/edit?slide=id.p1#slide=id.p1) (20 min)
    * [[Gene Ontology Lab from Meg]], and [Gene Ontology Lab from Ryan](https://github.com/ryandkuster/EPP_575_RNA_26/wiki/Lab-07%3A-GO-Lab) (20 min)
    * All materials from Ryan available here: [Option 1](https://github.com/mestato/EPP622_2026/wiki/Option-1)
2. Pangenomes (ANR328)
    * Discussion Paper [Tentative]: [Pangenome graphs and their applications in biodiversity genomics
](https://www.nature.com/articles/s41588-024-02029-6)
    * Lab: [Test 4, Option 2](https://github.com/mestato/EPP622_2026/wiki/Option-2)
        * Reflecting as a group: Now that we have a graph, what can we actually do with it?
    

## Module/Test 4 — Choose Your Own Adventure, Part II

* Assigned: November 11th
* Project plan due (Option 3 only): November 19th
* Final due date: December 8th

This exam/module has three options. Pick the one that interests you most — do not do more than one (unless you just want to, which is ok with me). Budget plenty of time. And don't forget to *plan around* compute time. Real data takes time to run. Start now.

* [[Option 1]] - RNASeq - Meg and Ryan will hold class sessions or you can explore the material on your own.
* [[Option 2]] - Pangenomes - Zane will hold help sessions or you can do the project on your own.
* [[Option 3]] - Make up your own project - obviously on your own. (You must submit a project plan by 11/19 for this option)


