# Manifest and Metadata
Before running the pipeline, you'll need a manifest file and metadata that matches the manifest. The script detailed in this section is useful for collecting the data for Stuart Lab studies into one file. However, it is not necessary to run this script if you are using your own data. 
## Manifest file layout
To access reads, QIIME2 requires a manifest file mapping samples to sequence read file paths. This manifest file is a tsv with three columns: `sample-id`, `forward-absolute-filepath`, and `reverse-absolute-filepath`. Each row contains the id for a sample to be processed followed by the absolute path to the forward reads and the absolute path to the reverse reads.  
## Generating manifest and metadata
The script `make_manifest_metadata.py` subsets the metadata for samples from the target study then searches the input directory and pulls out paths to files that are labelled with the sample ids from the target study. The script then creates a manifest for the pipeline. It then uses the manifest ids to index the metadata, pairing replicates with samples and generating new metadata for just the target samples. The new metadata and manifest files are required as input for the pipeline. `make_manifest_metadata.py` handles duplicate values in the metadata as well as labelled duplicate read files. This data handling is specific to this project and this metadata.
### Arguments
`--metadata` Path to metadata file. Assumes excel file with at least the columns "DamBaseline", "JuneJulyTemporal", "EbonyTemporal", and "Filter". *This may be abstracted as necessary before implementation into the pipeline*.  
`--study` One of four studies "DamBaseline", "JuneJulyTemporal", "EbonyTemporal", or "Filter"  
`--data` Directory containing data. Assumes file structure where data is contained in multiple subdirectories.  
# Database Files
Database files are located in this repository and will be accessed with no input from the user. However, if you would like to use different database files, you can pass your own database files (in qiime format) to `--crabs_database_seq`, `--crabs_database_tax`, `--blast_database_seq`, and `--blast_database_tax`. Refer to [Command Line Arguments](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Command-Line-Arguments) for more information.
## Files for VSEARCH and Naive Bayes steps
The default database files were generated with CRABS and pull from the MIDORI2 and MitoFish databases. They are located in the `crabs_db_files` directory. These files should be sufficient for most pipeline runs. However, if you would like to update them or create your own database files, refer to R. Patel's [CRABS workflow](https://github.com/richapatel138/WildMileDB). Note: when I built this database, I couldn't access the MIDORI website from CRABS, so I had to manually download and extract the most current MIDORI database.
## Files for BLAST
BLAST runs with a different database built on sequences from NCBI. These files are located in the `blast_db_files` directory and like the CRABS files are the default for the pipeline. If you would like to retrieve the most current 12S vertebrate sequences from NCBI, you can run the `build_blast_database.py` script. Once again, the default database files should be sufficient for both steps. 
# Quality Control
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