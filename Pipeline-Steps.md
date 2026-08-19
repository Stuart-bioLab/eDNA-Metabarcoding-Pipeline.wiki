## Data importing
The first step of the pipeline takes a manifest file supplied with the `--manifest` argument and imports reads into QIIME2 archive format using `qiime tools import`. This archive file is how the pipeline accesses the reads for all subsequent processes. The import step can take some time, so there is an option to pass the pipeline a previously-create archive file. If you have run the pipeline before or already imported reads for [quality control](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#quality-control), you can pass the archive file with the `--archive` argument. This will bypass the import step.
## Trimming
The next step trims primers from the reads, removing the primer sequence since the target barcode sequence does not contain this sequence. First, reverse complement primers are trimmed. Then, regular primers are trimmed. Both trimming steps use `qiime cutadapt trim-paired`. Primers are passed to pipeline using the `--forward_primer` and `--reverse_primer` arguments.
## Denoising
Reads are denoised and resolved into amplicon sequence variants (ASVs) using `qiime dada2 denoise-paried`.
## Assigning taxonomy
Taxonomy is assigned to ASVs in a three-step process.
### VSEARCH
First, VSEARCH assigns ASVs that have exact matches to sequences in the database (100% identity) using the command `qiime feature-classifier classify-consensus-vsearch`.
### Naive Bayes Classifier
Then, any sequences that are not classified to the species level are filtered out and re-imported into qiime. The command `qiime rescript evaluate-fit-classifier` is used to train the Naive Bayes model. Then, `qiime feature-classifier classify-sklearn` is used to run the model on the remaining ASVs.
### Nucleotide BLAST
Finally, any ASVs that are still not classified to the family level are filtered out, re-imported, and run through BLAST using the command `qiime feature-classifier classify-consensus-blast`.
## Filtering