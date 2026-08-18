## Data importing
Takes manifest file and imports reads into archive file using `qiime tools import`. This file is how the pipeline accesses the reads for subsequent processes. 
## Trimming
Removes primers from the reads using `qiime cutadapt trim-paired`. Before normal trimming, the reverse complement primers are trimmed. 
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