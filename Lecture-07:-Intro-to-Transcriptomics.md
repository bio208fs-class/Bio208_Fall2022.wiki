
## Biological topics

* Measuring gene expression using RNA-seq
* Updating gene annotation using expression data


## Computing topics

* [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/) -- the Gene Expression Omnibus
* More adventures in R
* Visualizing data using heat maps

## New R libraries

* [RColorBrewer](https://cran.r-project.org/package=RColorBrewer) -- a package for specifying useful color schemes to represent data, based on [ColorBrewer 2.0](https://colorbrewer2.org/)

## Example data

* [GEO Accession GSE11209](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE11209) -- data from the first paper to describe the RNA-seq method:

  *  Nagalakshmi U, Wang Z, Waern K, Shou C et al. The transcriptional landscape of the yeast genome defined by RNA sequencing. Science 2008 Jun 6;320(5881):1344-9. PMID: 18451266 [paper link](https://pubmed.ncbi.nlm.nih.gov/18451266/)


## In class activities

* 

* Example data
  * [`ACT1-coding.fsa`](https://github.com/bio208fs-class/Bio208_Fall2022/raw/main/S288C_YOL086C_ADH1_coding.fsa) -- coding sequence for actin in Saccharomyces cerevisiae 


* Common unix text manipulation commands
  * `less`, `head`, `tail`
  * `echo`
  * Redirection operators: `>`, `>>`, `<`  
  * `cat`
  * `tac` and `rev`
  * `fold` (see also `fmt`)
  * `tr`
  * `sed`
  * `sort`
  * `uniq`
  * `cut`
    * Dealing with special characters such as `\n`, `\t`
  * `paste`
  * `join`

* Looping or iterating at the command line using `for` loops or `parallel`

* Introduction to [`awk`](https://github.com/Bio724/Bio724-Lecture-Notes/blob/main/lecture-awk/awk.md) [time allowing]

* See the [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/index.html#SEC_Contents) for additional details


## Post class lecture notes with examples

* [Lecture notes: Class Session 3](https://github.com/bio208fs-class/Bio208_Fall2022/blob/main/workbook/lecture03-notes.md)


## Assignment 03


### Biological concept: Gene ontology

* Read the following papers / websites: 

  * [NIGMS: What is an ontology?](https://www.nigms.nih.gov/education/Inside-Life-Science/Pages/what-is-an-ontology.aspx)

  * Ashburner M, Ball CA, Blake JA, Botstein D, Butler H, Cherry JM, Davis AP, Dolinski K, Dwight SS, Eppig JT, Harris MA, Hill DP, Issel-Tarver L, Kasarskis A, Lewis S, Matese JC, Richardson JE, Ringwald M, Rubin GM, Sherlock G. Gene ontology: tool for the unification of biology. The Gene Ontology Consortium. Nat Genet. 2000 May;25(1):25-9. doi: 10.1038/75556. PMID: 10802651; PMCID: PMC3037419.

  * Answer the following questions: a) What is an ontology? b) What were some of the key motivations for creating a standardized ontology for describing genes?; c) What are the three standard categories in gene ontologies? d) Give an example of how gene ontologies can be used in biological / biomedical investigation. Submit your answers as a PDF document.
    

### Computing 

* Read "Computing Skills for Biologists", Chap 01 


  1. Show how to create a directory called `lecture03` in your home directory 
  2. Show how to create two subdirectories `~/lecture03/example_data` and `~/lecture03/tmpdir`
  3. Use `echo` and the output redirection operator `>` to create a file in `~/lecture03/tmpdir`  called `thomas_paine.txt` that contains the phrase "These are the times..."
  4. Show how to move `thomas_paine.txt` to your home directory
  5. Show how to delete the directory `lecture03/tmpdir` 
  6. Show how to use `wget` to download the reference genome (FASTA format) and associated GFF annotation for S. cerevisiae from [NCBI](https://www.ncbi.nlm.nih.gov/genome/?term=s+cerevisiae%5Borgn%5D), saving the data in `lecture03/example_data`
  7. Show how to use `gunzip` to decompress the FASTA and GFF files you downloaded
  8. In your home directory create symbolic links, `yeast_genome.fna` and `yeast_annotation.gff`, to the source files in `lecture03/example_data`
  9. Show how to compute the size of the uncompressed yeast GFF file
  10. Show how to create a file that gives the unique set of "seqids" (=Chromosomes) from column 1 of the GFF file
  11. Show how to use unix command line tools `grep`, `cut`, `sort`, and `uniq` to compute a list of all the recognized types of features in the yeast genome (each feature type should appear only once in your list)
  12. Show how to derive a GFF file from `yeast_annotation.gff` that contains only features found on yeast chromosome I (NC_001133.9)
  13. Show how to compute the number of genes that are annotated on yeast chromosome I (NC_001133.9)


Submit your answers for the above computing tasks as a plain text file, with "code blocks" delimited in "markdown" style with three backticks as shown below:

````
1. Computing the size of the Yeast GFF file:

```
... your computations here ...
```

2. List of Yeast annnotation feature types:

```
... your computations here ...
```

````




