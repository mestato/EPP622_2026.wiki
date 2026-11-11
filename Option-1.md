## For all tracks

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

**Project plan (Option 3 only):** graded pass/revise, not scored, but **not submitting one by November 19th costs you 10 points off the final grade.** The plan exists to keep you from discovering on December 1st that your plan is impossible. Template is at the end of this document.

---

## Option 1. RNA-Seq from Scratch

**Learn a complete differential expression workflow by working through the EPP 575 RNA-Seq course materials on your own or in class.** ryan and/or I will be in the classroom 11/17, 11/19, 11/24 and 12/1 to work through the materials and help guide you.

Materials: <https://github.com/ryandkuster/EPP_575_RNA_26/wiki>

This is the most structured option in the test. The work is in doing it carefully and understanding what each step produces. If you have never done an expression analysis, this is a great option. If you already took EPP 575 with Ryan, you cannot do this option.

### What to do

1. Work through the RNASeq labs from the beginning: quality assessment, trimming, read mapping, quantification, and differential expression. Use the course data provided in the materials.
2. Document every step on **your own** wiki as you go. Do not just link to Ryan's wiki and say "I did this." Your wiki should contain the actual commands you ran, on our systems, with your paths.
3. Produce, at minimum:
   - A MultiQC report covering your raw reads and your trimmed reads.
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
1. Within your list of top DEGs, what is the log 2 fold expression between normal and cold stress for COR and CBF? (See figure 9 in the paper) Are the COR and CBF up or down regulated in the cold stressed samples? 
2. Walk through your mapping qc and featureCounts output. What fraction of reads mapped uniquely? Is anything in those numbers a red flag, and how would you know?  What percent of reads are unmapped, multimapping and no feature? What do each of these categories mean?  Is anything in those numbers a red flag, and how would you know?  
3. Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?
4. Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.
