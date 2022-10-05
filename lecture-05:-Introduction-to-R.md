

## Practical tools

* Manage your scholarly references using reference manager software
  * [Zotero](https://www.zotero.org/) -- free and open source. Integrates with your browser and MS Word, Google Docs, and Libre Office. My recommendation.
  * Some other references manager tools
    * Commercial: EndNote, Papers, Mendeley
    * Non-commercial: JabRef, BibDesk



## Introduction to R

* Why learn R?
* Getting oriented in RStudio
* Using R as a calculator
* Introduction to data types and data structures in R
  * Vectors
  * Lists
  * Data frames
* Show how to install a package in R
  * Install the tidyverse "meta-package"
  * Install the knitr package
* Introduction to R notebooks and R Markdown
* Load some  data into R 
* Introduction to ggplot
  * Strip plots
  * Histograms
  * Box plots
  * Scatter plots
* Introduction to dplyr for data wrangling


## Slides and Lecture notes

* [Intro to R Slides](https://github.com/Bio724/Bio724-Lecture-Notes/raw/main/lecture-intro-R/R-intro.pdf)

* [Intro to ggplot slides](https://github.com/Bio724/Bio724-Lecture-Notes/raw/main/lecture-ggplot-dplyr/ggplot-intro-slides.pdf)
    - [ggplot cheat sheet](https://github.com/rstudio/cheatsheets/blob/main/data-visualization-2.1.pdf)

* [Intro to dplyr slides](https://github.com/Bio724/Bio724-Lecture-Notes/raw/main/lecture-ggplot-dplyr/dplyr-intro-slides.pdf)
    - [dplyr cheat sheet](https://github.com/rstudio/cheatsheets/blob/main/data-transformation.pdf)

## Example data sets

  * *Saccharomyces cerevisiae* genes, mRNAs, and transcripts (derived from the reference genome GFF annotation file for strain S228c)
    * [`saccharomyces_genes_mRNAs_exons.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/saccharomyces_genes_mRNAs_exons.tsv) -- tab-delimited file
    * [`saccharomyces_assembly_info.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/saccharomyces_assembly_info.tsv) -- a tab-delimited file of assembly stats for the S. cerevisiae reference genome
  * *Cryptococcus neoformans var. neoformans* genes, mRNAs, and transcripts (derived from the reference genome GFF annotation file for strain JEC21)
    * [`cryptococcus_genes_mRNAs_exons.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/cryptococcus_genes_mRNAs_exons.tsv) -- tab-delimited file
    * [`cryptococcus_assembly_info.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/cryptococcus_assembly_info.tsv) -- a tab-delimited file of assembly stats for the *C. neoformans var. neoformans* reference genome


## Assignment

* Read and work through the examples in Chapters 2-4, 6, 7 in [Statistical Computing for Biologists](https://bio723-class.github.io/Bio723-book/index.html)

* Read and work through the examples in the following sections of "Computing Skills for Biologists"
  * Chapter 8, sections 8.1 - 8.9
  * Chapter 9


1. Create an R Markdown notebook  that illustrates the following features of the Markdown format. 

    For a detailed discussion of R Markdown formatting see the [R Markdown Manual](https://bookdown.org/yihui/rmarkdown/markdown-syntax.html). For a quick overview, see the [R Markdown Cheatsheet](https://github.com/rstudio/cheatsheets/blob/main/rmarkdown.pdf).

    Submit this as an R markdown document named `netid-assignment-05-partI.Rmd` (replace `netid` with your actual netid).


     * Includes a title and author (your name and NetID)

     * Has first, second, and third level headers

     * Includes a un-ordered list with at least two levels

     * Includes an ordered (numbered) list with at least two levels

     * Includes emphasized (italic), bold, and verbatim (monospaced) text.

     * Includes a hyperlink to a [website](https://www.youtube.com/watch?v=dQw4w9WgXcQ).

     * Includes a footnote.

     * Includes an R code block illustrating some numerical computations.

2. Using the data you gathered for [Assignment 01](https://github.com/bio208fs-class/Bio208_Fall2022/wiki/Lecture-01%3A-Introduction-and-course-overview#assignment-01) create a tab-delimited file with three columns: 1) Species Name; 2) Genome size in bases; 3) Estimated number of genes. Name this file `netid-genomesize-vs-genenumber.tsv` (replace `netid` with your actual netid).

    Using the data file you created, show how to create a scatter plot using functions from the `ggplot` library that shows the relationship between genome size (x-axis) and the number of genes (y-axis).  Show your work in a data file `netid-assignment-05-partII.Rmd` (replace `netid` with your actual netid).

    Submit your TSV file and the markdown file.

    In addition, submit a document (PDF file preferred) that gives the citations for the papers you used as sources for your table. Format your citations in Chicago Manual of Style author-date format (this is one of the default formatting options included with Zotero).



<!-- 2. Using the  data file `cryptococcus_genes_mRNAs_exons.tsv`, derived from the GFF annotation of the fungal pathogen *Cryptococcus deneoformans*, to compute the following. 

      * Generate a histogram showing the lengths of genes in *Cryptococcus*
      * Compute the mean and median length of a gene in *Cryptococcus*
      * Compute the standard deviation of gene length in *Cryptococcus*
      * Generate a histogram showing the lengths of exons in *Cryptococcus*
      * Compute the mean and median length of an exon in *Cryptococcus*
      * Generate a boxplot comparing the distribution of exons lengths across different chromosomes in *Cryptococcus*

    Submit these computations in an R markdown document named `netid-assignment-05-partII.Rmd` (replace `netid` with your actual netid). -->