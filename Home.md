# Welcome to the FastqToGeneCounts wiki!

<b>This section is partially completed, please check back later</b><br><br>

This is a [snakemake{:target="_blank"}](https://snakemake.readthedocs.io/en/stable/) workflow
This is a <a href="https://snakemake.readthedocs.io/en/stable/" target="_blank">snakemake</a> workflow that aims to do several things, using as much parallelization as possible: 
1. Given a CSV file containing: <a href="https://www.ncbi.nlm.nih.gov/sra" target="_blank">SRR Codes</a>, a target output name, and <a href="https://www.illumina.com/science/technology/next-generation-sequencing/plan-experiments/paired-end-vs-single-read.html" target="_blank">Paired End or Single End</a> reads
2. Generate genome files using <a href="https://physiology.med.cornell.edu/faculty/skrabanek/lab/angsd/lecture_notes/STARmanual.pdf" target="_blank">STAR</a>
3. Download each SRR code in parallel using <a href="https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/" target="_blank">prefetch</a>
4. Unpack the `.sra` files using <a href="https://github.com/rvalieris/parallel-fastq-dump" target="_blank">parallel-fastq-dump</a>, generating `.fastq.gz` files
5. Optionally trim the resulting `.fastq.gz` files (using <a href="https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/" target="_blank">Trim Galore</a>)
6. Perform <a href="https://www.bioinformatics.babraham.ac.uk/projects/fastqc/" target="_blank">FastQC</a> on the parallel-fastq-dump files, and optionally on the resulting trimmed files
7. Perform STAR align on files from parallel-fastq-dump (or trim) files to the generated genome files
8. Perform <a href="https://multiqc.info" target="_blank">MultiQC</a>, using the files from parallel-fastq-dump, FastQC, and STAR algner
