## Description of the workflow

### Reads pre-processing
 * `fastp` to trim primers, remove low-quality reads

### USEARCH Workflow
 * `usearch -fastq_mergepairs` to fuse the _R1 and _R2 pairs
 * `usearch -fastq_filter` convert FASTQ to FASTA, main filtering has been done by `fastp`
 * `usearch -fastx_uniques` to dereplicate identical sequences
 * `usearch -unoise3` to identify the representative sequences (ASVs)
 * `usearch -otutab` to map the merged reads (FASTQ) against the ASV database and quantify the hits per sample
 * `usearch -sintax` to annotate the taxonomy of each ASV identified

### Qiime2 workflow
 *  Convert TSV _feature table_ to BIOM
 *  Import BIOM table and ASV FASTA file as Qiime2 artifacts

## Relevant scripts