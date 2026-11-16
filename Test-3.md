## Test 3 Choose Your Own Adventure

In class help days: November 10th, 12th, 17th

Due date: November 17th

This exam has four options. Pick the one that interests you most — do not do more than one (unless you just want to, which is ok with me).

For all tracks:
* Document your work on a wiki as you go, using the best practices we’ve learned: every command you ran, where the inputs came from, and where your outputs live. Someone else should be able to reproduce your work from the wiki alone.
* Give the full path to every output file you are asked to produce.
* Finish with a written reflection (at least 150 words, no maximum) answering the questions for your track.

You are graded on your process, your evaluation of the results, and the quality of your reasoning.

* Wiki documentation - 20% 
* Reproducible commands / scripts - 20% 
* Correct generation and presentation of results (stats, output file paths) - 25% 
* Reflection: depth and reasoning - 35% 

### Option 1. Structural Variants. 
Re-do the Cher Brave SV workflow from lab, but against the whole genome instead of chromosome 9 alone, and interpret what changes.

What to do:
* Use the Cher Brave read set.
* Start from the already-trimmed reads from the lab. Do not re-run fastplong.
* Map the trimmed reads to the whole genome with minimap2 (in the lab you mapped only to chromosome 9). 
* Generate mapping statistics from the resulting BAM. Put the full path to the stats file in your wiki.
* Call structural variants on that BAM with cuteSV.
* Generate statistics on the VCF with bcftools and SURVIVOR. Put the full path to the stats file in your wiki.

Deliverables

* Wiki documentation of the full workflow
* Stats from bam file.
* Stats from vcf file.
* A table comparing chromosome 9 results from lab vs. whole-genome results
* Reflection (~150 words; no minimum, but answer all questions):
  * Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.
  * How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?
  * This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.

### Option 2. Genome Assembly - How does Hi-C improve genome assembly and scaffolding?
Find a published genome for a species of your choice that has both long read and Hi-C data. Your goal is to re-assemble with and without Hi-C reads, evaluate the resulting assemblies, and interpret the result. 

(Slightly easier option - do this with the Discula genome assembly from class.)

Choose a species and locate the data. Find a genome publication for a species you are interested in (or that you think is cool). For your own sanity, choose a haploid or diploid organism with a genome smaller than 300 Mb per haplotype. If assembling a larger genome from public data would directly benefit your research, meet briefly with Meg or Zane before you begin to discuss what data exists and what is achievable in the exam period.

Start a wiki and document
* Citation for the genome publication
* Accessions for the data you downloaded (SRA/ENA run IDs, BioProject)
* Reported genome size, ploidy, and assembly statistics from the publication — you will compare your results against these
* Assemble your genome with hifiasm using long reads only.
* Assemble the genome again with hifiasm using long reads + Hi-C.
* Run contiguity stats with bbmap (`stats.sh`) and completeness stats with compleasm on both.
* Present the two assemblies side by side in a single table.

Deliverables: wiki documentation, stats table, full paths to both assemblies, reflection.

Reflection (~150 words; no minimum, but answer all questions)

* What is the value of Hi-C data in the hifiasm assembly process? Did it improve your assembly? Which specific metrics changed, and what does that change tell you?
* Did any metric stay the same or get worse when Hi-C was added? Explain why that makes sense given what Hi-C data actually measures.
* Where does Hi-C fall short? No wrong answers, but ground your perspective in the stats you actually produced.



### Option 3. Genome Scaffolding - JuiceBox
Find a published genome for a species of your choice that has both long read and Hi-C data. Your goal is to assemble, evaluate the assemblies, and work with Juicebox to improve scaffolding. 

Choose a species with both long reads and Hi-C reads available and locate the data. Find a genome publication for a species you are interested in (or that you think is cool). For your own sanity, choose a haploid or diploid organism with a genome smaller than 300 Mb per haplotype. If assembling a larger genome from public data would directly benefit your research, meet briefly with Meg or Zane before you begin to discuss what data exists and what is achievable in the exam period.

Start a wiki and document
* Citation for the genome publication
* Accessions for the data you downloaded (SRA/ENA run IDs, BioProject)
* Reported genome size, ploidy, and assembly statistics from the publication — you will compare your results against these
* Assemble your genome with hifiasm using long reads + Hi-C.
* Run contiguity stats with bbmap and completeness stats with compleasm.
* If your organism is diploid, concatenate hap1 and hap2 into a single diploid reference.
* Map the Hi-C reads to that reference.
* Manually scaffold your genome in Juicebox. It does not need to be perfect — document what you tried. Take a screen capture before and after at least one of your manual edits.

Deliverables: wiki documentation, stats table, before/after contact map screenshots, a short log of the edits you made in Juicebox, reflection.

Reflection (~150 words; no minimum, but answer all questions)

* Describe one specific edit you made in Juicebox (a join, break, inversion, or reorder). What in the contact map told you it was needed, and how did the map change afterward?
* What does a misassembly look like in a contact map compared to a correct assembly? Describe the signal you were actually looking for.
* You mapped Hi-C reads to a concatenated diploid reference. What problems does that create for reading the contact map, and how did it affect your confidence in your edits?


### Option 4. Genome Annotation. 
Find a published genome for a species of your choice that has both long read and Hi-C data. Your goal is to assemble, evaluate the assemblies, and annotate. 

Choose a species and locate the data. Find a genome publication for a species you are interested in (or that you think is cool). For your own sanity, choose a haploid or diploid organism with a genome smaller than 300 Mb per haplotype. If assembling a larger genome from public data would directly benefit your research, meet briefly with Meg or Zane before you begin to discuss what data exists and what is achievable in the exam period.

* Start a wiki and document
* Citation for the genome publication
* Accessions for the data you downloaded (SRA/ENA run IDs, BioProject)
* Reported genome size, ploidy, and assembly statistics from the publication — you will compare your results against these
* Assemble your genome with hifiasm, using whatever data you have available.
* Run contiguity stats with bbmap and completeness stats with compleasm in nucleotide mode.
* Annotate your assembly with Helixer.
* Run compleasm again in protein mode on the Helixer-predicted proteins.
* Compare the nucleotide and protein results in a single table.

Deliverables: wiki documentation, stats table (nucleotide vs. protein completeness), basic annotation summary (gene count, mean gene length, mean exons per gene), reflection.

Reflection (~150 words; no minimum, but answer all questions)

* Where do your nucleotide and protein compleasm results disagree? What does a gene that is complete at the nucleotide level but missing or fragmented at the protein level tell you — about your assembly, about Helixer, or about both?
* How reasonable does your Helixer annotation look? Use your gene count and structure summary, compared against the published annotation for your species, to support your answer.
* How could you use the assembly and the annotation together in your own research? Be specific about the question you would ask and which output you would actually need.


