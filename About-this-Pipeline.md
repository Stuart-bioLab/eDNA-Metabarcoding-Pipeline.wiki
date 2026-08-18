# What this Pipeline Does
The main Python pipeline handles data processing. It goes from raw sequence read data to feature table. Intermediate files are output at several steps of the pipeline and are detailed below.
# How to Use this Pipeline
## Activating the Conda Environment
All of the dependencies are contained in a conda environment already loaded on the workspace. Before running the pipeline, activate the conda environment by running `conda activate qiime2-env`.
### Dependencies
If you would like to recreate the environment used for the pipeline, you will need to install conda. Information for installing conda is found [here](https://www.anaconda.com/docs/getting-started/miniconda/install/linux-install). After installing conda, you will need to install the following:  
```
QIIME2 v.2025.4.0  
BioPython v.1.85  
openpyxl v.3.1.5
```
## Running the Pipeline
After activating the conda environment, this pipeline can be run by using the command `python metabarcoding_pipeline.py`. There are several required arguments, but most of them are covered by the config file. The only argument the user needs to supply is either a `--manifest` or and `--archive`. More information can be found on the Arguments page **(LINK)**.
