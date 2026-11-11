### Details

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

**Bring your own question.** Use your own data, your lab's data, or public data, and apply what we've covered this semester to something you actually need done.

This is the highest-ceiling and highest-risk option. It is a good choice if you want to learn something new. We will grade based on effort and thoughtfulness, not absolute success. 

The most common failure in a test like this is not picking something too hard — it's picking something too *big*. Three small genomes analyzed well beats eight large genomes that never finished. Launch jobs early and write your wiki while it runs.

If at any point you realize your project isn't going to work, **tell us** — reducing scope with a week left is a normal part of computational research. Discovering it the night before is not going go well.

### Constraints

- The project must use genomics tools and data at a level comparable to the other options in total work, i.e. a real analysis with real outputs.
- It must produce quantitative results — statistics, tables, figures — that you interpret. "I installed and ran X" is not a project.
- It must include at least one point of comparison or evaluation: two tools, two parameter sets, your result vs. a published result, or your result vs. a biological expectation. 

### Some things that will make good projects

- Benchmarking two tools you're deciding between for your own research. 
- Picking option 3 or 4 from the previous test (genome assembly plus either juicebox or annotation)
- Variant calling and population structure on a modest resequencing panel.
- Phylogenomics from a set of single-copy orthologs
- Organellar genome assembly and annotation across a set of accessions.
- Metagenome or amplicon analysis from an environmental or host-associated sample set.
- Building a reproducible, documented pipeline (Nextflow/Snakemake) around an analysis you currently run by hand, with evidence it reproduces your manual result.

### Deliverables

- Project plan, submitted November 19th.
- Wiki documentation of the full workflow.
- Full paths to all major inputs and outputs.
- Your quantitative results, in tables and/or figures.
- Reflection.

### Reflection (\~150 words minimum; answer all questions)

1. State your question and answer it with your results. Be specific and cite your numbers.
2. What is your comparison or evaluation, and what did it tell you? 
3. What is the weakest part in your analysis? The strongest?
4. What did you have to change from your November 19th plan (if anything), and what did that teach you about scoping computational work?
5. What is the next step?

---

## Project Plan Template (Options 2 and 3)

**Due November 19th. Bullet points are fine. Short is fine. **

1. **Short summary.** What are you doing?
2. **The question.** What will you be able to say at the end that you can't say now?
3. **Data.** Species, accessions/BioProjects, genome sizes, file sizes, assembly quality stats. Where it will live on disk. Confirm you have already located it.
4. **Analyses and Tools.** What you'll run, and whether it has a conda install option or you have to build it. Any additional analysis steps.
5. **Fallback.** What is the step most likely to fail? If that step doesn't finish or doesn't work, what is the reduced version you turn in? 
6. **What you need from us.** Software installs, storage, accounts, a meeting?

