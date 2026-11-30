## Option 1 RNASeq

- Document your work on a wiki as you go, using the best practices we've learned: every command you ran, where the inputs came from, and where your outputs live. Someone else should be able to reproduce your work from the wiki alone.
- Give the full path to every output file you are asked to produce.
- Finish with a written reflection (at least 150 words, no maximum) answering the questions for your track.

You are graded on your process, your evaluation of the results, and the quality of your reasoning.

| Category | Weight |
| --- | --- |
| Wiki documentation | 20% |
| Reproducible commands / scripts | 20% |
| Correct generation and presentation of results (stats, output file paths) | 25% |
| Reflection: depth and reasoning | 35% |

**Goal:** Learn a complete differential expression workflow by working through the EPP 575 RNA-Seq course materials on your own or in class.** ryan and/or I will be in the classroom 11/17, 11/19, 11/24 and 12/1 to work through the materials and help guide you.

**Materials:** <https://github.com/ryandkuster/EPP_575_RNA_26/wiki>

**Paper:** Yanglin Ding et al 2022. [CPK28-NLP7 module integrates cold-induced Ca2+ signal and transcriptional reprogramming in Arabidopsis](https://www.science.org/doi/full/10.1126/sciadv.abn7901)


**This is the most structured option in the test.** The work is in doing it carefully and understanding what each step produces. If you have never done an expression analysis, this is a great option. If you already took EPP 575 with Ryan, you cannot do this option.

### What to do

1. Work through the RNASeq labs from the beginning: quality assessment, trimming, read mapping, quantification, and differential expression. Use the course data provided in the materials.
2. Document every step on **your own** wiki as you go. Do not just link to Ryan's wiki and say "I did this." Your wiki should contain the actual commands you ran, on our systems, with your paths.
3. Produce, at minimum:
   - A MultiQC report covering your raw reads and your trimmed reads. (Update from 11/23/26 - we found that the reads didn't need trimming in the labs and didn't do trimming, so you can provide raw read multiqc)
   - Mapping statistics for every sample from samtools stats, combined with multiqc (this is not in Ryan's labs, but we learned it in module 2)
   - A DESeq2 (or equivalent) results table of differentially expressed genes, with your significance thresholds stated explicitly.
   - At least two diagnostic/result plots — e.g. PCA or sample-distance heatmap, plus an MA plot or volcano plot.
4. **Go one step past the materials.** Pick one of the following and do it:
   - A functional enrichment analysis (GO or KEGG) on your DE gene set, and interpret the top terms biologically.
   - A re-analysis with one parameter or tool swapped (different trimming stringency, different aligner, different normalization/filtering threshold), with a direct comparison of how many genes change call status and why.
   - A heatmap of the top \~50 DE genes with sample clustering, interpreted against the experimental design.
   - Redo the same pipeline on a different set of data (maybe your own data!)

### Deliverables

- Wiki documentation of the full workflow, including a sample metadata table (sample ID → treatment/condition → SRA accession).
- Full paths to: MultiQC report(s), BAMs, counts matrix, DE results table.
- Mapping summary table.
- Your two required plots plus whatever your "one step past" produced.
- Reflection.

### Reflection (\~150 words minimum; answer all questions)
1. Within your list of top DEGs, what is the log 2 fold expression between normal and cold stress for COR and CBF? (See figure 9 in the paper) Are the COR and CBF up or down regulated in the cold stressed samples? (To answer, look at the top 200 DEGs, not just the top 20. You can check your output csv file.)
2. Walk through your mapping qc and featureCounts output. From STAR, what fraction of reads mapped uniquely, unmapped, and multimapped? Is anything in those numbers a red flag, and how would you know?  For featureCounts, what percent of reads have features (assigned), unassigned due to multimapping, unassigned due to lack of a feature, and unassigned due to abiguity? What do each of these categories mean?  Is anything in those numbers a red flag, and how would you know?  
3. Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?
4. Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.
