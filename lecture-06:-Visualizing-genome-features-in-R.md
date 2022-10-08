


## Visualizing genome features using R

* Drawing chromosomes using ggplot functions
* Looking for spatial patterns on genomes 
* Joining data using relational joins
* Drawing gene schematic diagrams using gggenes


## New R libraries

* [gggenes](https://wilkox.org/gggenes/index.html) -- a library based on ggplot for drawing gene arrow maps.



## Example data sets

  * *Saccharomyces cerevisiae* genes, mRNAs, and transcripts (derived from the reference genome GFF annotation file for strain S228c)
    * [`saccharomyces_genes_mRNAs_exons.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/saccharomyces_genes_mRNAs_exons.tsv) -- tab-delimited file
    * [`saccharomyces_assembly_info.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/saccharomyces_assembly_info.tsv) -- a tab-delimited file of assembly stats for the S. cerevisiae reference genome
    * [`go_slim_mapping.tab`](http://sgd-archive.yeastgenome.org/curation/literature/go_slim_mapping.tab) -- a tab-delimited file giving Gene Ontology (GO) "Slim" Terms. See the companion [README](http://sgd-archive.yeastgenome.org/curation/literature/go_slim_mapping.README) and the discussion of [GO Subsets](http://geneontology.org/docs/go-subset-guide/) on the Gene Ontology consortium website.

## In class lecture notes

* [lecture06_inclass.Rmd](https://raw.githubusercontent.com/bio208fs-class/Bio208_Fall2022/main/workbook/lecture06_inclass.Rmd)


## Assignment

### Data files for assignment

* [`cryptococcus_genes_mRNAs_exons.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/cryptococcus_genes_mRNAs_exons.tsv) -- a tab-delimited file with genes, mRNAs, and transcripts for the fungal pathogen *Cryptococcus neoformans var. neoformans*. This data file was derived from the reference genome GFF annotation file for strain JEC21.

* [`cryptococcus_assembly_info.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/cryptococcus_assembly_info.tsv) -- a tab-delimited file of assembly stats for the *C. neoformans var. neoformans* reference genome


 Using the data file `cryptococcus_genes_mRNAs_exons.tsv`,  compute the following.   Submit your solutions in an R markdown document named `netid-assignment-06.Rmd` (replace `netid` with your actual netid). 

  * Generate a histogram showing the lengths of genes in *Cryptococcus*
  * Compute the mean and median length of a gene in *Cryptococcus*
  * Compute the standard deviation of gene length in *Cryptococcus*
  * Generate a histogram showing the lengths of exons in *Cryptococcus*
  * Compute the mean and median length of an exon in *Cryptococcus*
  * Generate a boxplot comparing the distribution of gene and exons lengths across different chromosomes in *Cryptococcus*
  * CHALLENGING: Generate a data frame that contains the top 10 genes with the largest number of exons in *Cryptococcus* (hint: grouping on the "parent" and "locus_name" columns will be useful for this task)
  
     Here's what the data frame I calculated to solve this looks like:
      ```
        parent             locus_name exon_count
        <chr>              <chr>           <int>
      1 rna-XM_024657553.1 CNG02240           42
      2 rna-XM_024658143.1 CNL04240           36
      3 rna-XM_024658405.1 CNN01650           35
      4 rna-XM_024656393.1 CNA07700           34
      5 rna-XM_024657783.1 CNI00970           34
      6 rna-XM_024657796.1 CNI01260           33
      7 rna-XM_024656723.1 CNC02260           32
      8 rna-XM_024657231.1 CNE02840           32
      9 rna-XM_024657167.1 CNE01060           31
      10 rna-XM_024657182.1 CNE01480           31
      ```
  * By my calculations, the Cryptococcus gene with the most exons is [CNG02240](https://fungidb.org/fungidb/app/record/gene/CNG02240), also known as TCO4.  This gene has 42 exons and encodes a kinase that is likely involved in stress responses. Use the `gggenes` library to draw a schematic diagram showing the gene region and exon structure of CNG02240.

