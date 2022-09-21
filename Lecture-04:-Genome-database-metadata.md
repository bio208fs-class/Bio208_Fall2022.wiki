
## Genomic Topic(s)
  * Carrying out a high level assessment of genome assemblies available in NCBI GenBank

## Computing Topic(s)
  * Iteration
  * Introduction to Awk

## Lecture Notes
  * [Iterating at the command line](https://github.com/bio208fs-class/Bio208_Fall2022/blob/main/workbook/unix-iteration.md)
  * [Lecture notes: Class Session 4](https://github.com/bio208fs-class/Bio208_Fall2022/blob/main/workbook/lecture04-notes.md)

## Assignment 04

### Data
Analyze the GenBank assembly summary file available at this link: https://ftp.ncbi.nlm.nih.gov/genomes/genbank/assembly_summary_genbank.txt

A description of the columns of this data file is available at: https://ftp.ncbi.nlm.nih.gov/genomes/README_assembly_summary.txt

### Questions

Show how to **COMPUTE** answers to the following questions using Unix command line tools:

* How many assemblies are documented in `assembly_summary_genbank.txt`?

* If a genome assembly is good enough to be included in the RefSeq database it is categorized as either a "reference genome" or a "representative genome" (column 5). If it's not in RefSeq than column 5 reads "na".  How many "reference genome" assemblies are there? How many "representative genome" assemblies?

* How many human genomes are there in GenBank? Organism names are given in column 8.

* What are the top 10 organisms (column 8) in terms of number of assemblies?

* The "assembly level" (column 12) indicates the completeness of genome assemblies, order from highest to lowest as: "Complete Genome", "Chromosome", "Scaffold", "Contig"? How many assemblies are **either** "Complete Genome" or "Chromosome" level?

* Generate a comma-delimited table giving the number of human genomes by assembly level. Your table should look something like, where `n1`, etc are replaced by the numbers you calculated

    ```
    Complete Genome,n1
    Chromosome,n2
    Scaffold,n3
    Contig,n4
    ```

* How many assemblies are available for organisms of the genus Saccharomyces?

* Create a table that gives the number of assemblies for each species in the genus Saccharomyces, sorted from most to least assemblies.
  
