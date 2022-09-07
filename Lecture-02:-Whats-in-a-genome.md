
## Biological topics

* How big are genomes?
* What is the nucleotide composition of genomes and genomic regions? What are the functional consequences of differences in nucleotide composition?
* What is a gene?
* How do we find genes in genomes?
* Besides protein-coding genes, what other types of functional elements are found in genomes?
* How does the number of genes scale with genome size?


## Computing topics

### Why use command line programs?

* Efficiency
* Repeatable and reproducible
* Building new programs from existing programs (pipelines)

### Working with your VM

* Review how to [log into your virtual machine using SSH](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/ssh-duke-vm.md)
* [Working with remote files](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/remote-files.md)
* [Configuring VS Code for Remote Development](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/remote-development-vscode.md)
  * [VS Code Tips](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/vscode-tips.md)

### Introduction to Unix

* [The Unix philosophy](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unix-philosophy.md)
* [Pipes and redirection](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unix-pipes.md)
* [Getting help at the command line](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/getting-help-unix.md)
* [Unix file system](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unix-filesystem.md)
* [Unix core utilities](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unix-coreutils.md)
  * [Unexpected sorting results](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unexpected-sorting.md)


## Resources

* [Genome Page at GenBank](https://www.ncbi.nlm.nih.gov/genome/)


### Genome file formats

* FASTA format -- the most commonly used plain text format for nucleotide and protein sequence data.  This [web page from the Zhang lab](https://zhanggroup.org/FASTA/) at UMich provides a nice concise desceription of the FASTA format.

* GFF format -- "Genome Feature Format", a plain text format for cataloguing recognized features in genomes.  This is a tab-delimited file with 9 columns, the details of which are described in the [GFF3 Specification](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md)



## In class activities

* Note: Windows users -- download and install the program [7-zip](https://www.7-zip.org/) so you can decompressed gzip'd files

* Download the SARS CoV-2 reference genome in FASTA format
  * How big is this genome? How did you figure this out? (COUNTING)
  * How many A, T, G, and C nucleotides? (FILTERING and COUNTING)
  * How many potential stop codons (TAA, TAG, TGA) are there in this genome? (MATCHING)

* Download the SARS CoV-2 genome annotation in GFF format
  * How many features are annotated?
  * What types of features are there?
  * How many "gene" features are there? 
  * What are the biggest and smallest genes? What is the median gene size?

* Connect to your VM both via the terminal and via VSCode
* Practice navigating the filesystem and creating and deleting files and directories from the shell
  * commands: `ls`, `pwd`, `cd`, `touch`, `rm`, `mkdir`, `rmdir`
* Learn to use the `man` and `apropos` commands to get help (see also https://explainshell.com/)
* Upload a file from your laptop to your VM using an SFTP client (Cyberduck)
* Download a file from the web directly to your VM using `wget`
* Illustrate how we can count characters, words, and lines using `wc`
* String matching, counting, and filtering using `grep`  
* Special characters such as `\n`, `\t`
* Manipulating columnar data using `cut`
* Sorting data using `sort`
* Finding unique elements using `set`
* Redirection operators: `>`, `>>`, `<`
* Pipes



## Assignment 02

* Read the following papers: 

    1. Snyder M, Gerstein M. Genomics. Defining genes in the genomics era. Science. 2003 Apr 11;300(5617):258-60. doi: 10.1126/science.1084354. PMID: 12690176.

    2. Brent MR. How does eukaryotic gene prediction work? Nat Biotechnol. 2007 Aug;25(8):883-5. doi: 10.1038/nbt0807-883. PMID: 17687368.

    For each paper: a) ) What "takeaways" did you come away with from reading the paper?; b) create a list of terms or concepts you found unclear or confusing or that you think need further explanation

* Work through the following tutorial (nothing to submit):

  * [The Linux Command Line for Beginners](https://ubuntu.com/tutorials/command-line-for-beginners) -- Read section 1-6. Ignore the bits about how to launch a terminal; since you're accessing your Linux VM remotely via SSH or VSCode you'll already be working at the terminal when you login.

  * [Regular expressions in Grep](https://linuxize.com/post/regular-expressions-in-grep/)

* Download the FASTA files and GFF annotation file for the [Yeast reference genome assembly](https://www.ncbi.nlm.nih.gov/genome/?term=Saccharomyces+cerevisiae) to your VM

  * Show how to use `grep` to compute the nucleotide composition of the yeast genome (# of A, T, G, and C) [remember to ignore case]
  * Show how to use the unix tools `grep`, `cut`, `sort`, and `uniq` to compute a list of all the recognized types of features in the yeast genome
  * How many genes are annotated on yeast chromosome I (NC_001133.9)


