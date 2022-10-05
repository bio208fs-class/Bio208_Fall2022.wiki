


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

## Assignment

### Data files for assignment

* [`cryptococcus_genes_mRNAs_exons.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/cryptococcus_genes_mRNAs_exons.tsv) -- a tab-delimited file with genes, mRNAs, and transcripts for the fungal pathogen *Cryptococcus neoformans var. neoformans*. This data file was derived from the reference genome GFF annotation file for strain JEC21.

* [`cryptococcus_assembly_info.tsv`](https://github.com/Bio724/Bio724-Example-Data/raw/main/cryptococcus_assembly_info.tsv) -- a tab-delimited file of assembly stats for the *C. neoformans var. neoformans* reference genome


 Using the data file `cryptococcus_genes_mRNAs_exons.tsv`,  compute the following. 

      * Generate a histogram showing the lengths of genes in *Cryptococcus*
      * Compute the mean and median length of a gene in *Cryptococcus*
      * Compute the standard deviation of gene length in *Cryptococcus*
      * Generate a histogram showing the lengths of exons in *Cryptococcus*
      * Compute the mean and median length of an exon in *Cryptococcus*
      * Generate a boxplot comparing the distribution of gene and exons lengths across different chromosomes in *Cryptococcus*
      * CHALLENGING: Generate a data frame that contains the top 10 genes with the largest number of exons in *Cryptococcus* (hint: grouping on the "parent" and "locus_name" columns will be useful for this task)
      * By my calculations, the Cryptococcus gene with the most exons is [CNG02240](https://fungidb.org/fungidb/app/record/gene/CNG02240), also known as TCO4.  This gene has 42 exons and encodes a kinase that is likely involved in stress responses. Use the `gggenes` library to draw a schematic diagram showing the gene region and exon structure of CNG02240.

    Submit these computations in an R markdown document named `netid-assignment-06.Rmd` (replace `netid` with your actual netid). 