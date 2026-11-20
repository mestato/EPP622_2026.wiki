Go to [ISAAC Open On Demand](https://login2.isaac.utk.edu/pun/sys/dashboard) then navigate to the "Interactive Apps" and click on RStudio Server 2026.

* Account: ISAAC-UTK0505
* Partition: short
* QOS: short
* Hours: 3
* Cores: 4
* Working directory: /lustre/isaac24/proj/UTK0505/YOURUSERID/rnaseq/03_deseq2
(you will need to create this directory first)
* Leave the rest alone



R code below. [This vignette](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html) is your new best friend. 

Lets tell R where to find all the packages then load them all up
```
.libPaths(c("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/R"))
library(tidyverse)
library(tximport)
library(GenomicFeatures)
library(txdbmaker)
library(pheatmap)
library(DESeq2)
library(apeglm)
library(EnhancedVolcano)
library(ggpubr)
```

even though i specified a working directory during set up, it didn't work.  so check and reset if needed
```
getwd()
setwd("/lustre/isaac24/proj/UTK0505/mstaton1/hide/rnaseq/04_deseq2")
```



Find our counts files (*ReadsPerGene.out.tab)
```
count_files <- list.files("../02_star", pattern = "ReadsPerGene\\.out\\.tab$",
                           full.names = TRUE)
count_files
```

```
################################################################################
# load counts, metadata, and create deseq objects
################################################################################

# list the featureCounts output files
count_files <- list.files("../03_featureCounts", pattern = "\\.counts\\.txt$",
                           full.names = TRUE)

count_files

# derive clean sample names from file names (strip path + suffix)
sample_names <- gsub("\\.counts\\.txt$", "", basename(count_files))
sample_names

# featureCounts output format:
#   line 1  = "# Program:featureCounts ..." comment (skip with comment.char)
#   header  = Geneid, Chr, Start, End, Strand, Length, <bam path>  (one sample per file)
# We only need the Geneid (col 1) and the count column (last column, named
# after the bam file path used in the featureCounts command).
count_list <- lapply(count_files, function(f) {
  tab <- read.table(f, header = TRUE, sep = "\t", row.names = 1,
                     comment.char = "#", check.names = FALSE)
  tab[[ncol(tab)]]          # last column = counts for this sample's bam
})

count_matrix <- as.data.frame(count_list)
colnames(count_matrix) <- sample_names

# gene ids (same order/genes across all featureCounts files)
gene_ids <- rownames(read.table(count_files[1], header = TRUE, sep = "\t",
                                 row.names = 1, comment.char = "#",
                                 check.names = FALSE))
rownames(count_matrix) <- gene_ids

# make sure counts are integers for DESeq2
count_matrix[] <- lapply(count_matrix, as.integer)

head(count_matrix)

# build metadata directly from sample names, e.g. "Col_0h_rep1"
samples <- data.frame(
  sample_id = sample_names,
  time      = sub("^Col_(0h|3h)_rep[0-9]+$", "\\1", sample_names),
  replicate = sub("^Col_(0h|3h)_rep([0-9]+)$", "\\2", sample_names)
)

# convert fields to factors; set "0h" as the reference level
samples$time      <- factor(samples$time, levels = c("0h", "3h"))
samples$replicate <- factor(samples$replicate)

# sanity check: sample order in metadata must match count matrix columns
stopifnot(all(samples$sample_id == colnames(count_matrix)))

################################################################################
# build the DESeq2 object
################################################################################
dds <- DESeqDataSetFromMatrix(
  countData = count_matrix,
  colData   = samples,
  design    = ~ time
)

dds <- DESeq(dds)
# plot dispersion
plotDispEsts(dds)
# https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#dispersion-plot-and-fitting-alternatives

################################################################################
# summarize results
################################################################################
# our simple model lets us make a very simple results object
res <- results(dds)

head(res)
summary(res)

# order the results by smallest padj, then largest absolute log change
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]

# save the file
write.csv(res_ord, file="star_featurecounts_results.csv")

# get a list of the groupings (to use in contrasts if > 2 groups are in your design)
resultsNames(dds)


# perform variance stabilization transformation (move data to a scale less influenced by highly expressed genes)
vsd <- vst(dds)

# plot a PCA using the vst object, color groups by time (0 vs. 3 hours)
plotPCA(vsd, intgroup = c("time"))


# create a contrast with alpha cutoff (first list item is condition from samples object)
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))

# make a MA plot of differential expression
plotMA(res_time, ylim=c(-12,12))

# now create a contrast in the opposite direction
res_time <- results(dds, alpha = 0.05, contrast = c("time", "0h", "3h"))

# does the MA plot look identical?
plotMA(res_time, ylim=c(-12,12))

# run this, then click on a point on the plot, be sure to hit "Finish" in the upper right of the plot
idx <- identify(res$baseMean, res$log2FoldChange)

# now see the gene name of that point
rownames(res)[idx]

# manually filter the file down to desired padj level...
res_sig <- as.data.frame(res[ which(res$padj < 0.05),])

# ...and sort based on log2fold values ()
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]

# write the significant results to file
write.csv(res_sig, file="star_featurecounts_sig_results.csv")

# make a detailed volcano plot
EnhancedVolcano(res, x = 'log2FoldChange',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)

# create a plot for a single gene using the normalized counts
plotCounts(dds, gene="gene-AT4G25480", intgroup="time")

# create a heatmap using the vst object from above (top 20 genes based on log2foldChange)
mat <- assay(vsd)[ head(order(-abs(res$log2FoldChange)), 20), ]
mat <- mat - rowMeans(mat)
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)
```