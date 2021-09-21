# Welcome to the FastqToGeneCounts wiki!

<b>This section is partially completed, please check back later</b><br><br>

This is a [snakemake](https://snakemake.readthedocs.io/en/stable/) workflow that aims to do several things, using as much parallelization as possible: 
1. Given a CSV file containing: [SRR Codes](https://www.ncbi.nlm.nih.gov/sra), a target output name, and [Paired End or Single End](https://www.illumina.com/science/technology/next-generation-sequencing/plan-experiments/paired-end-vs-single-read.html) reads
2. Generate genome files using [STAR](https://physiology.med.cornell.edu/faculty/skrabanek/lab/angsd/lecture_notes/STARmanual.pdf)
3. Download each SRR code in parallel using [prefetch](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/)
4. Unpack the `.sra` files using [parallel-fastq-dump](https://github.com/rvalieris/parallel-fastq-dump), generating `.fastq.gz` files
5. Optionally trim the resulting `.fastq.gz` files (using [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/))
6. Perform [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) on the parallel-fastq-dump files, and optionally on the resulting trimmed files
7. Perform STAR align on files from parallel-fastq-dump (or trim) files to the generated genome files
8. Perform [MultiQC](https://multiqc.info), using the files from parallel-fastq-dump, FastQC, and STAR algner


Ultimately, the results of this project will be a series of `.fastq.gz` files available, along with reports from FastQC and MultiQC. The `.fastq.gz` files may be used in further analysis

### Sections
1. [Getting started](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Getting-Started)
2. [Downloading](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Downloading)
3. [Installing](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Installing)
4. [Running](https://github.com/JoshLoecker/FastqToGeneCounts/wiki/Running)
