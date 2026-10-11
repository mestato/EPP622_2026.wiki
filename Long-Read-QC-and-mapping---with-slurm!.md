### Background
Two dogwood (<i>Cornus florida</i>) cultivars from UTK, ['Cherokee Brave'](https://www.gardenia.net/plant/cornus-florida-cherokee-brave) and ['Appalachian Spring'](https://www.gardenia.net/plant/cornus-florida-appalachian-spring-flowering-dogwood) were sequenced with PacBio Hifi  with the goal of assembling high quality, haplotype resolved genome assemblies and mapping the locus for leaf and bract color. See [Hamm et al 2025](https://pubmed.ncbi.nlm.nih.gov/41345555/). 

### Project Set up

We need software. Lets start a new conda environment
```
conda create -name svs fastplong minimap2 cutesv samtools
conda activate svs
```


Lets start a new space for this lab session
```
cd /lustre/isaac24/proj/UTK0505/<yourusername>
mkdir module3
cd module3
mkdir 01_fastplong
```

Now we will go find the HiFi reads on NCBI. I have already downloaded them in `/lustre/isaac24/proj/UTK0505/module3_data` but if you ever need to download ncbi files, here's how to do it with sra-toolkit:
**You do not need to do this**
```
conda install sra-tools

# HiFi sequencing of Appalachian Spring Run 2 (SRR34660596)
prefetch SRR34660596
fasterq-dump SRR34660596

# Cherokee Brave HiFi Run 3 (SRR34635021)
prefetch SRR34635021
fasterq-dump SRR34635021

# Compress
pigz *.fastq 
```

### Fastplong - QC and trimming in one!
