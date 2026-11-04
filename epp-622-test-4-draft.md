# Test 4 — Choose Your Own Adventure, Part II

**Assigned:** November 9th
**Project plan due (Options 2 and 3 only):** November 19th
**Final due date:** December 8th

This exam has three options. Pick the one that interests you most — do not do more than one (unless you just want to, which is ok with me).

Budget roughly **10 hours of your own effort**. Compute time doesn't count against that, but *planning around* compute time does — an assembly or a pangenome build that takes two days of wall clock is fine, as long as you launch it early. Start now.

---

## For all tracks

- Document your work on a wiki as you go, using the best practices we've learned: every command you ran, where the inputs came from, and where your outputs live. Someone else should be able to reproduce your work from the wiki alone.
- Give the full path to every output file you are asked to produce.
- Finish with a written reflection (at least 150 words, no maximum) answering the questions for your track.
- Record **what broke**. Every track in this test will fail at least once. A short "things that went wrong and how I fixed them" section on your wiki is required, and it counts toward your documentation score.

You are graded on your process, your evaluation of the results, and the quality of your reasoning.

| Category | Weight |
| --- | --- |
| Wiki documentation | 20% |
| Reproducible commands / scripts | 20% |
| Correct generation and presentation of results (stats, output file paths) | 25% |
| Reflection: depth and reasoning | 35% |

**Project plan (Options 2 and 3):** graded pass/revise, not scored, but **not submitting one by November 19th costs you 10 points off the final grade.** The plan exists to keep you from discovering on December 1st that your genomes are 3 Gb each. Template is at the end of this document.

---

## Option 1. RNA-Seq from Scratch

**Learn a complete differential expression workflow by working through the EPP 575 RNA-Seq course materials on your own.**

Materials: <https://github.com/ryandkuster/EPP_575_RNA_26/wiki>

This is the most structured option in the test — the path is laid out for you, there is no project plan to submit, and you always know what the next step is. The work is in actually doing it carefully and understanding what each step produces, rather than in designing anything. If you have never done an expression analysis,this is a great option. If you already took EPP 575 with Ryan, you cannot do this option.

### What to do

1. Work through the course wiki from the beginning: quality assessment, trimming, read mapping, quantification, and differential expression. Use the course data provided in the materials.
2. Document every step on **your own** wiki as you go. Do not just link to Ryan's wiki and say "I did this." Your wiki should contain the actual commands you ran, on our systems, with your paths.
3. Produce, at minimum:
   - A MultiQC report covering your raw reads and your trimmed reads.
   - Mapping statistics for every sample (a single summary table, not a wall of log files).
   - A counts matrix (genes × samples).
   - A DESeq2 (or equivalent) results table of differentially expressed genes, with your significance thresholds stated explicitly.
   - At least two diagnostic/result plots — e.g. PCA or sample-distance heatmap, plus an MA plot or volcano plot.
4. **Go one step past the materials.** Pick one of the following and do it:
   - A functional enrichment analysis (GO or KEGG) on your DE gene set, and interpret the top terms biologically.
   - A re-analysis with one parameter or tool swapped (different trimming stringency, different aligner, different normalization/filtering threshold), with a direct comparison of how many genes change call status and why.
   - A heatmap of the top \~50 DE genes with sample clustering, interpreted against the experimental design.

### Deliverables

- Wiki documentation of the full workflow, including a sample metadata table (sample ID → treatment/condition → SRA accession).
- Full paths to: MultiQC report(s), BAMs, counts matrix, DE results table.
- Mapping summary table.
- Your two required plots plus whatever your "one step past" produced.
- Reflection.

### Reflection (\~150 words minimum; answer all questions)

1. Walk through your QC-to-mapping numbers. What fraction of reads survived trimming, and what fraction mapped uniquely? Is anything in those numbers a red flag, and how would you know? Cite the actual numbers.
2. Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate is misbehaving, what would you do about it in a real project — and what are the consequences of dropping it?
3. Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.
4. You set a p-adjusted and a fold-change cutoff. Justify them. How many genes would you have called at a cutoff one step more permissive, and does your biological story survive that change?

---

## Option 2. Graph-Based Pangenomics

**Build a pangenome from chromosome-scale genomes and use it to answer something a single reference genome cannot.**

A single linear reference throws away everything that is not in that one individual. This track is about building the alternative and seeing, concretely, what you get back.

### Choose your genomes

- Find **at least 3** chromosome-scale genomes from a single species or genus. More is better up to a point — see the scoping note below.
- Keep them **small**. Target **under \~500 Mb per haplotype**, and smaller is genuinely better here. A 3-genome build of a 120 Mb fungal or insect genome will finish; a 5-genome build of a 2.5 Gb plant genome will not finish inside this exam, and that is the single most common way this track goes wrong.
- Assembly quality matters more than count. Scaffold-level junk will produce a garbage graph no matter which tool you use. Check contiguity and BUSCO/compleasm numbers *before* you commit.
- Sources: NCBI Genome / GenBank, Ensembl, Phytozome, the Darwin Tree of Life and ERGA collections, VGP. If your lab already has unpublished assemblies you'd like to use, that's fine — tell me in the plan.

### Choose your approach

| Approach | What it gives you | Good when |
| --- | --- | --- |
| **PGGB** | Unbiased, all-vs-all, reference-free base-level graph | Few genomes, small, closely related; you care about every variant including the messy ones |
| **Minigraph-Cactus** | Reference-anchored, base-level graph; scales better; clean VCF output | More genomes or bigger genomes; you want a VCF and coordinates you can map back to a reference |
| **GENESPACE** | Synteny and orthology across genomes (not a sequence graph) | Your question is about gene content, synteny, and structural rearrangement rather than base-level variation; you have good annotations |

Pick one and **justify the choice in your plan**. If you pick GENESPACE, you need annotations (GFF3 + proteins) for every genome — verify they exist before you commit.

### Choose at least 3 analyses

Pick any three from the menu below, or propose your own in the plan.

**Graph structure and content**

1. Graph summary statistics (`odgi stats` / `vg stats` / `gfatools stat`): total graph length, node and edge counts, path counts. Report and interpret.
2. **Core vs. accessory (pangenome openness).** Classify sequence by how many genomes carry it, build a presence/absence matrix, and report core / shell / cloud fractions.
3. **Rarefaction / pangenome growth curve.** Add genomes one at a time and plot total pangenome size. Is your pangenome open or closed, and can you even tell with 3–5 genomes?
4. **1D or 2D graph visualization** (`odgi viz`, `odgi draw`, Bandage on a subgraph) of a region with interesting structure. Explain what the picture is showing.

**Variation** 5. **Deconstruct the graph to a VCF** (`vg deconstruct`) and summarize variants by type and size. How many SVs, and what size distribution? 6. **Compare graph-derived variants to a linear-reference call set** for the same genomes (e.g. minimap2 + a SV caller, or published calls). Where do they agree and disagree? 7. **Characterize the largest structural variants** you find — size, location, and what genes they overlap.

**Genes and biology** 8. **Presence/absence variation of genes.** Using annotations, find genes present in some genomes and absent in others. Are they enriched for any functional class (resistance genes, transporters, transposon-adjacent)? 9. **Synteny and rearrangement** (GENESPACE riparian plot, or graph path comparison). Identify at least one inversion or translocation and describe the evidence. 10. **Interrogate one locus you care about.** Pull the subgraph around a gene relevant to your research and describe its haplotype structure.

**Methods** 11. **Parameter sensitivity.** Rebuild with one key parameter changed (PGGB `-p`/`-s`, Minigraph-Cactus settings) and quantify how the graph changes. This is a legitimate third analysis and often the most informative one. 12. **Map reads into the graph** (`vg giraffe`) for one sample and compare mapping rate to a linear reference.

### Deliverables

- Project plan, submitted November 19th.
- Wiki documentation of the full workflow, including accessions, citations, and assembly stats for every input genome.
- Full paths to: input genomes, the graph (GFA and/or `.og`), and all major outputs.
- A results table or figure for **each** of your three analyses.
- At least one figure you generated yourself.
- Reflection.

### Reflection (\~150 words minimum; answer all questions)

1. Why did you choose your tool, and — now that you've run it — was that the right call? Name a specific result that would have come out differently with one of the other two approaches.
2. What did the pangenome show you that mapping all your genomes to a single linear reference would have missed? Point to an actual result, not a general principle.
3. How much do you trust your core/accessory numbers (or your SV calls)? List the specific things that could be inflating or deflating them: assembly gaps, repeat collapse, annotation quality, parameter choices, the number of genomes.
4. You used 3–5 genomes. What would change with 50? Which of your conclusions is robust to sample size and which is an artifact of a small panel?
5. Where would a graph pangenome actually help in your own research, and what is the honest cost of getting there?

---

## Option 3. Create Your Own Project

**Bring your own question.** Use your own data, your lab's data, or public data, and apply what we've covered this semester to something you actually need done.

This is the highest-ceiling and highest-risk option. It is a good choice if you want to learn something new. We will grade based on effort and thoughtfulness, not absolute success. 

### Constraints

- The project must use genomics tools and data at a level comparable to the other options: roughly 10 hours of work, a real analysis with real outputs, not a literature review and not a toy example.
- It must produce **quantitative results** — statistics, tables, figures — that you interpret. "I installed and ran X" is not a project.
- It must include at least one point of **comparison or evaluation**: two tools, two parameter sets, your result vs. a published result, or your result vs. a biological expectation. This is what makes it gradeable.
- If your data are unpublished or sensitive, say so in the plan; we'll work out what you submit.

### Some things that will make good projects

- Variant calling and population structure on a modest resequencing panel.
- Repeat/TE annotation and comparison across related genomes.
- Phylogenomics from a set of single-copy orthologs, with support assessment.
- Organellar genome assembly and annotation across a set of accessions.
- Metagenome or amplicon analysis from an environmental or host-associated sample set.
- Benchmarking two tools you're deciding between for your dissertation.
- Building a reproducible, documented pipeline (Nextflow/Snakemake) around an analysis you currently run by hand, with evidence it reproduces your manual result.

### Deliverables

- Project plan, submitted November 19th.
- Wiki documentation of the full workflow.
- Full paths to all major inputs and outputs.
- Your quantitative results, in tables and/or figures.
- Reflection.

### Reflection (\~150 words minimum; answer all questions)

1. State your question and answer it with your results. Be specific and cite your numbers.
2. What is your comparison or evaluation, and what did it tell you? If your two approaches disagreed, which do you believe and why?
3. What is the weakest link in your analysis — the step where, if you're wrong, everything downstream is wrong? How would you shore it up with more time?
4. What did you have to change from your November 19th plan, and what did that teach you about scoping computational work?
5. What is the next step, and what would it take?

---

## Project Plan Template (Options 2 and 3)

**Due November 19th. One page is plenty. Bullet points are fine. I am checking scope, not prose.**

1. **Option and one-sentence summary.** What are you doing?
2. **The question.** What will you be able to say at the end that you can't say now?
3. **Data.** Species, accessions/BioProjects, genome sizes, file sizes, assembly quality stats. Where it will live on disk. Confirm you have already located it — a link, not a hope.
4. **Tools and versions.** What you'll run, and whether it is already installed/containerized on our systems or you have to build it.
5. **Analyses.** For Option 2, your three (or more) chosen analyses. For Option 3, your analysis steps and your required comparison/evaluation.
6. **Compute estimate.** Expected CPU, memory, and wall clock for the biggest step, and how you arrived at that number (tool docs, a paper, a test run on a subset). **A test run on one chromosome or a downsampled dataset is the best thing you can put here.**
7. **Timeline.** What is done by Nov 24, by Nov 30, by Dec 4.
8. **Fallback.** If the big step doesn't finish or doesn't work, what is the reduced version you turn in? Every plan needs one.
9. **What you need from us.** Software installs, storage, accounts, a meeting — ask now, not December 2nd.

---

## A note on scope

The most common failure in a test like this is not picking something too hard — it's picking something too *big*. Three small genomes analyzed well beats eight large genomes that never finished. Downsample. Subset to one chromosome for your test runs. Launch the long job early and write your wiki while it runs.

If at any point you realize your project isn't going to work, **tell us** — reducing scope with two weeks left is a normal part of computational research and costs you nothing. Discovering it on December 4th costs you a lot.