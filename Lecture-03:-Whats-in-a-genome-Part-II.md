
## Biological topics

* What types of functional features are annotated in genomes?
* Gene ontology


## Computing topics

### More Unix Tools

* [Pipes and redirection](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unix-pipes.md)
* [Unix core utilities](https://github.com/bio208fs-class/Bio208_Fall2022/blob/master/workbook/unix-coreutils.md)

## In class activities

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

* Download  the [Yeast reference genome GFF annotation file from NCBI](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/146/045/GCF_000146045.2_R64/GCF_000146045.2_R64_genomic.gff.gz) to your VM. It worth keeping a browser tab open with the [GFF Specification](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md) for reference.

  1. Show how to compute the size of this uncompressed GFF file
  1. Show how to use unix command line tools to compute a list of all the recognized types of features in the yeast genome
  1. Show how to create a derived GFF file that contains only gene features
  1. Show how to compute the number of genes that are annotated on yeast chromosome I (NC_001133.9)
  1. Create a file that gives the unique set of "seqids" (=Chromosomes) frp, column 1 of the GFF file
  1. CHALLENGING: Show how to use a for loop or the `parallel` command to compute the number of genes annotated on each chromosome
  1. MORE CHALLENGING: Show how to compute a table from the GFF files that gives the number of each feature type on each chromosome. Feature types should be the rows of the table, chromosomes should be the columns of the table. Note that this is similar, but not identical to, Table 2 in the "Life with 6000 genes" paper that you previously read.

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




