# What this Pipeline Does
The main Python pipeline handles data processing. It goes from raw sequence read data to feature table. Intermediate files are output at several steps of the pipeline and are detailed below.
# How to Use this Pipeline
## Running the Pipeline
First, clone this repository, then move into it using `cd eDNA-Metabarcoding-Pipeline`. Then, activate the conda environment (see below) and run the command `python metabarcoding_pipeline.py`. There are several required arguments, but most of them are covered by the config file. The only arguments the user needs to supply is a manifest file to `--manifest` and an extraction blank file to `--blank_metadata`. More information can be found on the Command Line Arguments [page](https://github.com/Stuart-bioLab/eDNA-Metabarcoding-Pipeline/wiki/Command-Line-Arguments).
## Activating the Conda Environment
All of the dependencies are contained in a conda environment already loaded on the workspace. Before running the pipeline, activate the conda environment by running `conda activate qiime2-env`.
### Dependencies
If you would like to recreate the environment used for the pipeline, you will need to install conda. Information for installing conda is found [here](https://www.anaconda.com/docs/getting-started/miniconda/install/linux-install). After installing conda, you will need to install the following:  
```
QIIME2 v.2025.4.0  
BioPython v.1.85  
openpyxl v.3.1.5
```
QIIME2 can be easily installed (per the QIIME2 [website](https://library.qiime2.org/quickstart/qiime2)) by creating a conda environment with its dependencies:
```
conda env create \
  --name qiime2-env \
  --file https://raw.githubusercontent.com/qiime2/distributions/refs/heads/dev/2025.4/amplicon/released/qiime2-amplicon-ubuntu-latest-conda.yml
```
After activating the new environment, BioPython and openpyxl can be installed like so:
```
conda install biopython=1.85 -c conda conda-forge bioconda
conda install openpyxl=3.1.5 -c conda conda-forge
```