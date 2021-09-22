## Overview
This is a relatively short section, as it only covers downloading the required components to run the workflow


### The workflow
One the command line, execute `git clone https://github.com/JoshLoecker/FastqToGeneCounts.git` to download this workflow into the current directory under a `FastqToGeneCounts` directory

If you would like to download to a specific directory, simply add this name to the end of the command:<br>
`git clone https://github.com/JoshLoecker/FastqToGeneCounts a_new_directory`

### Conda
On almost all high-performance clusters, conda is already installed. If it is not installed on your computer, [follow the guide](https://conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation) to install it for your system.

You can test if Conda is installed by executing `conda --version`. 

### CookieCutter
[CookieCutter](https://pypi.org/project/cookiecutter/) is a python package that sets up configuration files from project templates. Test if it is installed by executing `cookiecutter --version`.

If CookieCutter is not installed, execute `pip install cookiecutter` to install it. It is required later for setting up a [snakemake profile](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles)


<br>
<br>

[Go back to the Home Page](https://github.com/JoshLoecker/FastqToGeneCounts/wiki) <br>
[Continue to Setup](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Setup)
