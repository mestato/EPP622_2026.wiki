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

## Module 1: Command Line Linux and Sequence Homology 8/18-9/8

### Module 1 Grading
This module will last for 7 class periods. The grading will be as follows:
* 80% In person test, 10 minutes, see [[Test 1 Options]]
* 20% In class discussion participation

### Class 1. Tuesday August 18th
* Request an Isaac Account
  1. Go to the [HPSC home page](https://oit.utk.edu/hpsc/)
  2. Click the button in the left-hand navigation that says "Request an ISAAC Account".
  3. On the following page, click the button that says "I have a UT NetID"
  4. Then follow the prompts to log in and claim your personal account.
* Introductions
* [Join Slack](https://join.slack.com/t/utkstatonbioi-dyt2430/shared_invite/zt-476jqwspw-iN40YO7PnbgkGlunj178Fw)
* [Slides - Intro to Class](https://docs.google.com/presentation/d/1rKp20kdL7XZR02DHn-cZIOBOfdROfcBxSpO8DrIJ_vM/edit?usp=sharing)
* [[Test 1 Options]]
* Get logged on (see above)
* Homework: Reading:
  * Brandies and Hogg, 2021 [Ten simple rules for getting started with command-line bioinformatics](https://pmc.ncbi.nlm.nih.gov/articles/PMC7891784/)
  * Gauthier, 2019. [A brief history of bioinformatics](https://academic.oup.com/bib/article/20/6/1981/5066445)
  * [Lustre file system](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/file-systems-isaac-ng/) - Limits and policies


### Class 2. Thursday August 20th
* Discussion of reading, [[Class 2 Discussion Seeds]]
* Get data: [shell-lesson-data.zip](https://swcarpentry.github.io/shell-novice/data/shell-lesson-data.zip)
* [SWC 1](https://swcarpentry.github.io/shell-novice/01-intro.html)
* [SWC 2](https://swcarpentry.github.io/shell-novice/02-filedir.html)
* Homework: 
  * Finish/review SWC modules 1 and 2
  * Complete [Canvas Survey](https://utk.instructure.com/courses/263943/assignments/2833464)- abstract of your research, how bioinformatics is/will be important, and what skills you most want to learn

### Class 3. Tuesday August 25th
* Test 1 sign up on canvas was a fail - lets try google sheets - [New Test 1 Sign Up](https://docs.google.com/spreadsheets/d/1puU9Upg4MlitlbmTh3RWIBS_QXceVQwWPhhpu4Sruu0/edit?usp=sharing)
* [Slides - Computational Basics and HPCs](https://docs.google.com/presentation/d/1HNAY1zLV7t1vti2Qor_zhZhGIxPo9qYAKgRy4R5Pgsw/edit?usp=sharing)
* [SWC 3](https://swcarpentry.github.io/shell-novice/03-create.html)
* [SWC 4](https://swcarpentry.github.io/shell-novice/04-pipefilter.html)

* Optional quality of life improvements:
  * Change your prompt. After logging into isaac, in ~/.bashrc, to show full path add: ```PS1='\w\$ '```
  * Log in slightly faster and no need to DUO as many times. One your terminal (before SSHing anywhere), add to .ssh/config
```
Host sphinx 
	HostName sphinx.ag.utk.edu
	User mstaton1
	ControlMaster auto
	ControlPath ~/.ssh/socket_%C
	ControlPersist yes
Host isaac
	HostName login.isaac.tennessee.edu
	User mstaton1
	ControlMaster auto
	ControlPath ~/.ssh/socket_%C
	ControlPersist yes
```
* Homework: 
  1. Finish SWC module
  2. Read: Stephens et al. 2015. [Big Data: Astronomical or Genomical?](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1002195)
  3. Teach yourself (WARNING AI generated content ahead) [[the basics of BLAST and DIAMOND]]

Papers:
* Altschul et al, 1990. [Basic local alignment search tool](https://www.sciencedirect.com/science/article/pii/S0022283605803602?via%3Dihub). Key concepts: word-based seeding, high-scoring segment pairs (HSPs), and the statistical framework for E-values.
* Altschul et al, 1997. [Gapped BLAST and PSI-BLAST: a new generation of protein database search programs](https://academic.oup.com/nar/article/25/17/3389/1061651) Key concepts: gapped alignments and the position-specific scoring matrix (PSSM) framework - PSI-BLAST
* Buchfink, Xie & Huson, 2015. [Fast and sensitive protein alignment using DIAMOND](https://www.nature.com/articles/nmeth.3176) Key concepts: double-indexing approach, speed gain 
* Buchfink, Reuter & Drost, 2021. [Sensitive protein alignments at tree-of-life scale using DIAMOND](https://www.nature.com/articles/s41592-021-01101-x) Key concepts: --very-sensitive and --ultra-sensitive modes match BLASTP sensitivity while achieving an 80× speedup, why algorithmic efficiency matters at genomic scale

[Slides from last year](https://docs.google.com/presentation/d/1NecHweqYZ9HMICOp_YQnfKBCq_wmDiScjMQbIF_uFxE/edit?slide=id.g1500474a793_0_269#slide=id.g1500474a793_0_269) 



### Class 4. Thursday August 27th
* Discussion of reading, [[Class 4 Discussion Seeds]]
* VS Code Demo (Zane)
* Lab - [[BLAST and DIAMOND Lab]]

### Class 5. Tuesday September 1st
* [New Test 1 Sign Up](https://docs.google.com/spreadsheets/d/1puU9Upg4MlitlbmTh3RWIBS_QXceVQwWPhhpu4Sruu0/edit?usp=sharing) - make sure you are signed up
* No slides, straight to lab
* Lab - [[BLAST and DIAMOND Lab]]
  * [Share your results](https://docs.google.com/spreadsheets/d/1QvT8ZiKxmTZOVJ3QM4TPridFXrsMScBPfgTXycHMpYc/edit?usp=sharing)
* [SWC 5](https://swcarpentry.github.io/shell-novice/05-loop.html) - Loops
* Homework: Finish SWC module and reading:
  * Noble 2009. [A Quick Guide to Organizing Computational Biology Projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000424)
  * Sandve et al. 2013. [Ten Simple Rules for Reproducible Computational Research](https://doi.org/10.1371/journal.pcbi.1003285)

* Helpful Links:
  * VSCode Tutorials:
    * VSCode in 100 seconds: https://www.youtube.com/watch?v=KMxo3T_MTvY
    * VSCode Beginner's Tutorial: https://www.youtube.com/watch?v=ORrELERGIHs
  * Windows Subsystem for Linux (WSL2) Tutorials:
    * What Is The Windows Subsystem for Linux (WSL) For?!: https://www.youtube.com/watch?v=EAROgwvOV4s
    * How to Install WSL2 on Windows 11: https://www.youtube.com/watch?v=JzSZhdptuTs

### Class 6. Thursday September 3rd
* [[Class 5 Discussion Seeds]]
* Option 1 [Practice Test as a doc](https://docs.google.com/document/d/1_K1X9lwHRxDnr1-Hd-93lLHPC8QzQAxpfUpfumdBXBs/edit?usp=sharing), [Practice Test as pptx](https://docs.google.com/presentation/d/1OqTH1U-22zjzxWo7P7irfiY0i_zPNMSe/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true)
  * File: [middle_earth_test1.zip](https://github.com/mestato/EPP622_2026/raw/refs/heads/main/middle_earth_test1.zip)
* [[Test 1 Option 2 Practice Test]] - TBD, stay after class
* [SWC 6](https://swcarpentry.github.io/shell-novice/06-script.html) - Bash Scripts
* Readings for after test 1 (discussion next Thursday) - I will list readings below, but use them only in service to these questions (i.e. I don't expect you to spend a lot of time learning the chemistry of each platform other than Illumina because it is still dominant and what we are using).
  * Goodwin 2016 https://www.nature.com/articles/nrg.2016.49
  * Polonis 2025. https://academic.oup.com/clinchem/article/71/1/97/7933574
  * Questions:
    * For the 2016 "up and coming" platforms, are they still around? Why is Illumina still dominant? Do you think the new platforms mentioned in the 2025 paper are going to dethrone Illumina? Have you heard of any of them?
    * How does understanding the chemistry inform your understanding of how to process the data? Does every sequenced base originate from the target sample? (Hint: No. So what do you do about that?) What does the error profile of a read look like? What do you need to do about that? What are PCR amplification and optical artifacts and are they important?

### Class 7. Tuesday September 8th
Test - See Sign Up Times

## Module 2: Short Read Variation 9/10-10/1

[[Module 2]]

## Module 3: Long Read Assembly and Structural Variation 10/8-10/29

[[ISAAC topic request list]]

## Module 4: Pangenomes 11/5-12/1

## Future Readings


* UTK Resources
    * [https://oit.utk.edu/hpsc/](https://oit.utk.edu/hpsc/)
    * [UTK Research Computing and Storage Infrastructure Facilities](https://liveutk.sharepoint.com/sites/HPSC563/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FHPSC563%2FShared%20Documents%2FGeneral%2FDocumentation%2FSystem%20information%2FISAAC%2FISAAC%20Documents%2FFacilities%5Fdocuments%2F2025%2FISAAC%2DFacilities%2D20250116%2Epdf&parent=%2Fsites%2FHPSC563%2FShared%20Documents%2FGeneral%2FDocumentation%2FSystem%20information%2FISAAC%2FISAAC%20Documents%2FFacilities%5Fdocuments%2F2025&p=true&ga=1)
  * Talk to your lab/department. Do you use infrastructure at UTK, ORNL, or elsewhere? What the current limitations for UTK's research computing infrastructure? What should a long term strategic plan include and prioritize?
