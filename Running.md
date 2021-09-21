### This page is not yet complete

## Overview
This section goes over how to actually execute the workflow

---

To start, navigate to the directory that contains the downloaded workflow (i.e. it was downloaded with `git clone . . .`)





To perform a dry run, perform the following steps

Activate your conda environment (Step 4)
Call snakemake with a dry run: snakemake -j 1 -n
a. snakemake: Start snakemake
b. -j 1 (or --cores 1): Use 1 core for the dry run. We do not want to bog-down the login node on the cluster. More cores will not speed this process up
c. -n (or --dry-run): This is the dry run flag for snakemake
This will output a fair amount of information, showing which rules need to be completed. The pipeline can then be ran with SLURM by following the example scripts above




### Dry Run
It is **highly** recommended to start a dry-run first. A dry-run does several things:
1. Allows you to see what steps in the workflow need to be completed
2. Ensures preliminary configuration is set up correctly

A dry-run does not truly execute any component of the pipeline. No results will be generated.

Do the following to perform a dry-run

`snakemake --profile ~/.config/snakemake/slurm --cores 1 --dry-run`<br>
(NOTE: If you did not namek your CookieCutter profile `slurm`, replace the above line with its appropriate name)

After several seconds, many lines should fly by in the terminal. It should end with `This was a dry-run (flag -n). The order of jobs does not reflect the order of execution.`


### Execution
Once you have confirmed that a dry-run will execute successfully, it is time to start a real run of the workflow. This is done much in the same way as a dry run.

Execute the following to start the workflow:<br>
`snakemake --profile ~/.config/snakemake/slurm`
