Go to [ISAAC Open On Demand](https://login2.isaac.utk.edu/pun/sys/dashboard) then navigate to the "Interactive Apps" and click on RStudio Server 2026.

* Account: ISAAC-UTK0505
* Partition: short
* QOS: short
* Hours: 3
* Cores: 4
* Working directory: /lustre/isaac24/proj/UTK0505/YOURUSERID/rnaseq/03_deseq2
(you will need to create this directory first)
* Leave the rest alone



R code below.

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
setwd("/lustre/isaac24/proj/UTK0505/YOURUSERID/rnaseq/03_deseq2")
```



Find our counts files (*ReadsPerGene.out.tab)
```
count_files <- list.files("../02_star", pattern = "ReadsPerGene\\.out\\.tab$",
                           full.names = TRUE)
count_files
```

Get clean sample names from file names (strip path + suffix)
```
sample_names <- gsub("ReadsPerGene\\.out\\.tab$", "",
                      basename(count_files))
sample_names
```
We want column 2 for reads per gene (these do appear to be stranded but its noisy enough I'm just using col 2 here)
```
count_col <- 2

count_list <- lapply(count_files, function(f) {
  tab <- read.table(f, header = FALSE, sep = "\t", row.names = 1)
  tab <- tab[-(1:4), ]                 # drop the 4 summary rows
  tab[[count_col]]
})

count_matrix <- as.data.frame(count_list)
colnames(count_matrix) <- sample_names

# gene ids (same order/genes across all STAR files)
gene_ids <- rownames(read.table(count_files[1], header = FALSE, sep = "\t",
                                 row.names = 1))[-(1:4)]
rownames(count_matrix) <- gene_ids

# make sure counts are integers for DESeq2
count_matrix[] <- lapply(count_matrix, as.integer)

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
res <- results(dds, contrast = c("time", "3h", "0h"))
