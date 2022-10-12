
## Biological topics

* Measuring gene expression using RNA-seq
* Updating gene annotation using expression data


## Computing topics

* [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/) -- the Gene Expression Omnibus
* More adventures in R
* Visualizing data using heat maps

## Slides

* [RNA-seq-overview.pdf](https://github.com/bio208fs-class/Bio208_Fall2022/raw/main/RNA-seq-overview.pdf)

## Lecture LiveShare Link

* LiveShare link: https://prod.liveshare.vsengsaas.visualstudio.com/join?E4EEAECA8C1C551AC5CFC858109CF5C01EF6

* After class the R markdown notebook I build in class will be available here at https://github.com/pmagwene/bio208live



## New R libraries

* [RColorBrewer](https://cran.r-project.org/package=RColorBrewer) -- a package for specifying useful color schemes to represent data, based on [ColorBrewer 2.0](https://colorbrewer2.org/)

* [viridis](https://sjmgarnier.github.io/viridis/) -- more useful color schemes

* [readxl](https://readxl.tidyverse.org/) -- a package for reading tabular data from Microsoft Excel files.


## Data for in class work

Nagalakshmi U, Wang Z, Waern K, Shou C et al. The transcriptional landscape of the yeast genome defined by RNA sequencing. Science 2008 Jun 6;320(5881):1344-9. PMID: 18451266 [paper link](https://pubmed.ncbi.nlm.nih.gov/18451266/)

  * [GEO Accession GSE11209](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE11209) 
    * Use `wget` to download the file [GSE11209_RAW.tar](ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE11nnn/GSE11209/suppl/GSE11209_RAW.tar) to your Duke VM
    * `.tar` files are archives with multiple files. To "untar" the file once it's on your VM do:

      ```bash
      $ tar xvf GSE11209_RAW.tar
      ```

      This will result in four files: 

      ```
      GSM282598_README.txt.txt.gz
      GSM282598_all.unique.end3.txt.gz
      GSM282598_all.unique.exons.txt.gz
      GSM282598_all.unique.junctions.txt.gz
      ```

      The ones we care about are `GSM282598_README.txt.txt.gz` and `GSM282598_all.unique.exons.txt.gz`. These are zipped to minimize their size. To unzip them:

      ```bash
      $ gunzip GSM282598_README.txt.txt.gz
      $ gunzip GSM282598_all.unique.exons.txt.gz
      ```


  *  [Nagalakshmi_etal_2008_from_TableS4.xls](https://github.com/Bio724/Bio724-Example-Data/raw/main/Nagalakshmi_etal_2008_from_TableS4.xls) -- an excel file derived from the supplementary data of Nagalakshmi et al, giving the average log2(expression) of each yeast gene in their analysis


## Assignment 07

Read the following papers: 

  * Nagalakshmi U, Wang Z, Waern K, Shou C, Raha D, Gerstein M, Snyder M. The transcriptional landscape of the yeast genome defined by RNA sequencing. Science. 2008 Jun 6;320(5881):1344-9. doi: 10.1126/science.1158441. Epub 2008 May 1. PMID: 18451266; PMCID: PMC2951732.

  * Kelliher CM, Leman AR, Sierra CS, Haase SB. Investigating Conservation of the Cell-Cycle-Regulated Transcriptional Program in the Fungal Pathogen, Cryptococcus neoformans. PLoS Genet. 2016 Dec 5;12(12):e1006453. doi: 10.1371/journal.pgen.1006453. PMID: 27918582; PMCID: PMC5137879.

Answer the following questions, citing any sources you used to answer these questions.

  * What is polyadenylated RNA? What is complementary DNA (cDNA)? Why is polyadenylation relevant for making cDNA as part of the RNAseq protocol?  

  * What are 5' and 3' UTRs?

  * In what ways did RNA-seq help Nagalakshmi et al. improve the annotation of the yeast genome?

  * How did RNA-seq help Kelliher et al. study and compare the cell cycle in Saccharomyces cerevisiae and Cryptococcus neoformans?


