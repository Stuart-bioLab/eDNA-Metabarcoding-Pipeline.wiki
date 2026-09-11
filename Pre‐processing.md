# Before running the pipeline...
This page details pre-processing that must be completed prior to running the pipeline. The following scripts will generate a few files that you require. The first section outlines a script that makes a **manifest** that lists the filepaths to all forward and reverse reads you wish to run through the pipeline and a **metadata** file that matches samples to their respective field blanks and extraction blanks. The script assumes the data is on an external drive mounted to the PC and sample metadata is the file in the project directory. Running this first script will be required as new samples are sequenced and older manifest become outdated. The next section describes how to generate custom database files. The database files supplied with this repository should be sufficient, but it can be run if new sequences should be added. The final section outlines how to generate quality reports for reads. This information is helpful for deciding parameters such as dada2 truncation length.
## Generating manifest and metadata
The script `locate_samples.py` subsets the input metadata for samples from the target study then searches the input directory and pulls out paths to files that are labelled with the sample ids from the target study. The script then creates a manifest for the pipeline.
### Arguments
`--metadata` Path to metadata file. Defaults to the metadata in the project directory. You may pass your own metadata, but it must be in the same format at the file in project directory.  
`--study` One of four studies "DamBaseline", "JuneJulyTemporal", "EbonyTemporal", or "Filter"  
`--data` Directory containing data. Assumes file structure where data is contained in multiple subdirectories.  
`--file` If the script has already been run and `read_filepath_list.tsv` has already been generated, it can be passed to this argument to bypass the step that searches the data directory (which can take several minutes).
## Database Files
Database files are located in this repository and will be accessed with no input from the user. However, if you would like to use different database files, you can pass your own database files (in qiime format) to `--crabs_database_seq`, `--crabs_database_tax`, `--blast_database_seq`, and `--blast_database_tax`. Refer to [Command Line Arguments](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Command-Line-Arguments) for more information.
### Files for VSEARCH and Naive Bayes steps
The default database files were generated with CRABS and pull from the MIDORI2 and MitoFish databases. They are located in the `crabs_db_files` directory. These files should be sufficient for most pipeline runs. However, if you would like to update them or create your own database files, refer to R. Patel's [CRABS workflow](https://github.com/richapatel138/WildMileDB). Note: when I built this database, I couldn't access the MIDORI website from CRABS, so I had to manually download and extract the most current MIDORI database.
### Files for BLAST
BLAST runs with a different database built on sequences from NCBI. These files are located in the `blast_db_files` directory and like the CRABS files are the default for the pipeline. If you would like to retrieve the most current 12S vertebrate sequences from NCBI, you can run the `build_blast_database.py` script. Once again, the default database files should be sufficient for both steps. 
## Quality Control
Before running the pipeline, you may want to look at the quality of your sequence reads. This information is helpful for picking a truncation length for DADA2. Usually, you will want to truncate the reads at the point where quality begins to drop. First, import your reads into QIIME2 format. The archive created by the import step can be passed to the pipeline with the `--archive` argument to bypass importing later.
```
qiime tools import \
--type SampleData[PairedEndSequencesWithQuality] \
--input-path sample_manifest.tsv \ # this file comes from the make_manifest_metadata.py script
--input format PairedEndFastqManifestPhred33V2 \
--output-path sample_read_archive.qza # you can name the output file whatever you want
```
Then extract quality information.
```
qiime demux summarize \
--i-data sample_read_archive.qza \
--o-visualization sample_summary.qzv # you can name the output file whatever you want
```
You can then visualize the quality plots by visiting the QIIME2 [website](https://view.qiime2.org/) and dragging and dropping the .qzv file.