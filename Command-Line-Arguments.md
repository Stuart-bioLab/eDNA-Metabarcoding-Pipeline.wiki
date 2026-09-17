# Help at the Command Line
Command line arguments tell the pipeline how to run different processes and what data to use. Description of command line arguments follow but can also be accessed with `python metabarcoding_pipeline.py --help`.
# Input
`--manifest` A QIIME2-formatted manifest file. Refer to the [Pre-processing](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#manifest-and-metadata) section for more info.   
`--blank_metadata` file mapping sample ids to corresponding field and extraction blanks. Refer to the [Pre-processing](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#manifest-and-metadata) section for more info.  
`--archive` The first step of the pipeline is importing reads and storing them in an archive. This is how QIIME2 accesses the reads for the rest of the pipeline. If you have already run the pipeline once and have an archive file, you can skip the import step (which can be slow) by passing the archive with this argument. Refer to the [Pre-processing](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#manifest-and-metadata) section for more info.  
# Output
`--output` You can specify a directory to write output to. If the directory does not exist, it will be created. Files will be overwritten in the specified directory.
# Database files
`--crabs_database_tax` and `--crabs_database_seq` are used for the VSEARCH and Bayes steps of taxonomic assignment. They require the paths to the reference sequence and taxonomy files in qiime format. These files are generated using CRABS and are supplied in this repo. Refer to the [Database](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#database-files) section for more information.  
`--blast_database_tax` and `--blast_database_seq` are used for the BLAST step of taxonomic assignment. They require the paths to the reference sequence and taxonomy files in qiime format. These files are generated from NCBI and are supplied in this repo. Refer to the [Database](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#database-files) section for more information.  
# Parameters
## General
`--threads` Some functions called by the pipeline can run on multiple CPU cores. An integer passed with this argument tells the pipeline how many cores to use for applicable processes. If running from the lab computer, we have up to 24 threads. The default is 6.  
## Trimming
`--forward_primer` and `--reverse_primer` take, respectively, the sequences of the forward and reverse primers used for metabarcoding. This is used for the trimming step. The default is the [Riaz](https://doi.org/10.1093/nar/gkr732) primer, which we used for the metabarcoding study.  
## DADA2
`--trim_forward` and `--trim_reverse` each take an integer. These tell DADA2 where to trim reads before denoising. These can often be left on default.  
`--trunc_forward`, `--trunc_reverse` each take an integer. These tell DADA2 how much of the end of the reads should be removed before denoising. The regions removed usually correlate with a drop in read quality near the end of the sequence. The trunc arguments may need to be adjusted based on read quality reports. See [Quality Control](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Pre%E2%80%90processing#quality-control) for more information.  
## BLAST
`--perc_identity` takes a float < 1 and tells BLAST to drop any matches that are not similar enough to the query.  
`--query_cov` takes a float < 1 and tells BLAST to drop any matches that do not have enough coverage.  
`--max_accepts` takes an integer and tells BLAST to stop querying a sequence once it has the desired number of hits.
# Using a config file
If you'd like your run to be easily reproducible, you can store your arguments in a file called config.ini. If the pipeline is run with no arguments, it will use the arguments in this file as defaults. Refer to the file `config.ini` for formatting.
  