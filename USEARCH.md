## Description of the workflow

## Relevant scripts
 * **process_usearch.sh** (raw reads, fastp, USEARCH)
 * **import_usearch_in_qiime.sh** (convert ASV fasta file and OTU table to Qiime2 artifacts)
 * **process_qiime2.sh** (assign taxonomy, generate tree, perform core diversity  metrics - alpha div., beta div., PCoA plots...)

![Workflow](https://raw.githubusercontent.com/quadram-institute-bioscience/bambi-its/master/docs/its.png)


### Programs used

Pre-processing:
 * `fastp` to trim primers, remove low-quality reads

USEARCH:
 * `usearch -fastq_mergepairs` to fuse the _R1 and _R2 pairs
 * `usearch -fastq_filter` convert FASTQ to FASTA, main filtering has been done by `fastp`
 * `usearch -fastx_uniques` to dereplicate identical sequences
 * `usearch -unoise3` to identify the representative sequences (ASVs)
 * `usearch -otutab` to map the merged reads (FASTQ) against the ASV database and quantify the hits per sample
 * `usearch -sintax` to annotate the taxonomy of each ASV identified

Conversion to artifacts:
 * `qiime tools import`, and `biom convert`

Qiime2:
 * `qiime feature-classifier classify-sklearn` to assign taxonomy using a pre-trained ITS database (UNITE)
 * `qiime metadata tabulate`, `qiime feature-table summarize` to prepare visualization and summaries
 * `qiime taxa barplot` to prepare taxa bar plots
 * `qiime phylogeny align-to-tree-mafft-fasttree` to generate the features tree
 * `qiime diversity core-metrics-phylogenetic` to generate alpha and beta diversity plots
 * `qiime diversity alpha-group-significance` to check for significance in richness among sample groups
 * `qiime composition add-pseudocount`, `qiime composition ancom` to identify features differently abundant in different sample groups

