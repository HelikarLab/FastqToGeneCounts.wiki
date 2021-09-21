### This page is not yet complete

## Overview
This section of the wiki will demonstrate how to download not only this workflow, but also other items required to execute the workflow

## Download

### The workflow
One the command line, execute `git clone https://github.com/JoshLoecker/FastqToGeneCounts.git` to download this workflow into the current directory under a `FastqToGeneCounts` directory

If you would like to download to a specific directory, simply add this name to the end of the command:<br>
`git clone https://github.com/JoshLoecker/FastqToGeneCounts a_new_directory`

### Conda
On almost all high-performance clusters, conda is already installed. If it is not installed on your computer, [follow the guide](https://conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation) to install it for your system.

### CookieCutter
[CookieCutter](https://pypi.org/project/cookiecutter/) is a python package that sets up configuration files from project templates.

Execute `pip install cookiecutter` to install it. It is required later for setting up a [snakemake profile](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles)

## Setup
### Conda Environment
NOTE: These steps can take quite a long time
<br>

Choose a name for your conda environment. This tutorial wil be using `snakemake` for its environment name

1. Create a conda environment: `conda create -n snakemake`. Optionally, you can change the default location of the conda environment by following the prompt
2. Activate the conda environment: `conda activate snakemake`
3. Install mamba: `conda install -n snakemake -c conda-forge mamba`. This is [recommended by Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html), as Mamba is much faster, and Conda occationally has issues installing the most recent Snakemake version. 
4. Install snakemake: `mamba install -c bioconda -c conda-forge snakemake`
5. Test snakemake: `snakemake --version`. Ensure no errors occur, and the snakemake version is seen. The most recent version can be seen here

### Snakemake Profile Setup
([Reference](http://bluegenes.github.io/Using-Snakemake_Profiles/))

This section will assume you are setting up profiles for SLURM. If you are not, please reference the [Snakemake Profile's GitHub Page](https://github.com/Snakemake-Profiles/doc) and select your cluster's scheduler

Snakemake's profiles will allow us to submit jobs to slurm without having to write SLURM scripts.

1. Create the following directory with: `mkdor -p ~/.config/snakemake/slurm`
2. Create a configuration file: `touch ~/.config/snakemake/slurm/config.yaml`
3. Copy and paste the following contents into the `config.yaml` file:
   1. Change values as you like, but the ones listed here are generally good to go
   2. If you do decide to change value, **DO NOT** modify `use-conda`, `use-envmodules`, or `conda-frontend`. If these values are changed away from their current setting, snakemake **WILL** break
```
# Default Values
restart-times: 3
jobscript: "slurm-jobscript.sh"
cluster: "slurm-submit.py"
cluster-status: "slurm-status.py"
max-status-checks-per-second: 10
local-cores: 1
latency-wait: 60

# User-modified settings
jobs: 50
printshellcmds: True
max-jobs-per-second: 5  # Default is 1 job per second

# DO NOT MODIFY THESE VALUES
# Snakemake will break if these are changed from their current setting
use-conda: True
use-envmodules: True
conda-frontend: mamba
```

### Workflow Configuration

