## Overview
This is a fairly in-depth explanation on what needs to be done to execute the workflow. The general overview is:
1. Create a conda environment that contains the snakemake and mamba packages
2. Create a [snakemake profile](https://github.com/Snakemake-Profiles/doc)
3. Modify workflow configuration values

### Conda Environment
NOTE: These steps can take quite a long time
<br>

Choose a name for your conda environment. This tutorial wil be using `snakemake` for its environment name

1. Create a conda environment: `conda create -n snakemake`. Optionally, you can change the default location of the conda environment by following the prompt
2. Activate the conda environment: `conda activate snakemake`
3. Install mamba: `conda install -n snakemake -c conda-forge mamba`. This is [recommended by Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html), as Mamba is much faster, and Conda occationally has issues installing the most recent Snakemake version.
   1. `conda`: The conda command
   2. `install`: Install a package
   3. `-n snakemake`: Install a package into a specific conda environment
   4. `-c conda-forge`: Use the conda-forge channel to install the package
   5. `mamba`: The package to install
4. Install snakemake using mamba: `mamba install -c bioconda -c conda-forge snakemake`
   1. `mamba`: The mamba command
   2. `install`: Install a package
   3. `-c bioconda -c conda-forge`: Use the bioconda and conda-forge packages
   4. `snakemake`: The package to install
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
4. Execute `cookiecutter https://github.com/Snakemake-Profiles/slurm.git`, and follow the prompts to create the profile
   1. In this example, the profile name is `slurm`.
   2. The partition or cluster name is `batch`
5. Once this is done, create a new file named `cluster_config.yaml`
   1. Enter the data under the `# cluster_config.yaml` into it
   
```yaml
# config.yaml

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

```yaml
# cluster_config.yaml

__default__:
    account:  # your HCC username
    partition: batch # the partition you use (should not need to change)
    mail-user:  # your email (optional!)
    time: 360 # default time (in minutes, currently 6 hours, should not need to change)
    nodes: 1  # should not need to change
    ntasks: 40  # Can increase up to 
    mem: 25GB # default memory
```

### Workflow Configuration
When the workflow was first downloaded (from [The Workflow](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Download-and-Setup#the-workflow) section), a `snakemake_configuration.yaml` file was downloaded. Open this in your favorite text editor.

Six lines should be modified in this file. They are listed below, and their explanations are also below (the final option under `GENERATE_GENOME` does not need to be modified)
```yaml
MASTER_CONTROL: "controls/master_control.csv"
ROOTDIR: "results"
PERFORM_TRIM: True  # True or False (boolean)
GENERATE_GENOME:
  GENOME_SAVE_DIR: "genome/star"
  GENOME_FASTA_FILE: "genome/Homo_sapiens.GRCh38.dna.primary_assembly.fa"
  GTF_FILE: "genome/Homo_sapiens.GRCh38.104.gtf"
```

1. `MASTER_CONTROL`: The master control file you have. It is a CSV file, consisting of SRR codes, tissue/tag names, and a PE/SE column. An example file is as follows:

| SRR | tissue/tag | Paired End or Single End |
| :---: | :----------: | :------------------------: |
| SRR14231328 | naiveB_S1R1 | PE |
| SRR14231329 | naiveB_S1R2 | PE |
| SRR5110334 | naiveB_S3R1 | SE |
| SRR5110338 | naiveB_S3R2 | SE |
| SRR14231330 | nsmB_S1R1 | PE |
| SRR14231331 | nsmB_S1R2 | PE |

3. `ROOTDIR`: The root directory the results should be placed in. This is most likely going to be in your `/work` folder
4. `PERFORM_TRIM`: Should trim be performed? (Note: This value must be True or False. It can be capital or lowercase, the workflow will interpret it correctly)
5. `GENOME_SAVE_DIR`: The directory the genome directory should be saved/output to. This should be under your `/work` folder
6. `GENOME_FASTA_FILE`: The input genome fasta file that has been previously downloaded. This is most likely located under the `/work` folder as well
7. `GTF_FILE`: The input GTF genome file that has also been previously downloaded. Again, this is most likely located under the `/work` folder.

<br>

You do not need to edit any further files. Snakemake will pull the configurations you have set up in the `snakemake_config.yaml` file.

<br>

Once these steps are complete, the workflow should be prepared to execute. Continue to the next page to execute the workflow.

<br>
<br>

[Go back to Download](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Download) <br>
[Go forward to Running](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Running)
