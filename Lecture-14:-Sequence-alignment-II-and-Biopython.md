## Learning goals

* Learn how to use the Biopython library to work with and manipulate sequence data and sequence alignments
* Carry out sequence alignments of coronavirus nucleocapsid protein sequences

## Slides

* [Multiple Sequence Alignment](https://raw.githubusercontent.com/bio208fs-class/Bio208_Fall2022/main/bio208-multiple-sequence-alignment.pdf) 

## Tools

We'll be using the [Biopython](https://biopython.org/) library, a multiple sequence alignment tool called [MUSCLE](https://drive5.com/muscle/), and a command line tool from NCBI called [NCBI Datasets](https://github.com/ncbi/datasets). All of these can be installed on your VM via `conda`:

```
conda install biopython
conda install MUSCLE
conda install ncbi-datasets-cli
```

Also, make sure the `unzip` tool is installed on your VM by typing `which unzip`. You should see the following response:

```
$ which unzip
/usr/bin/unzip
```

If you don't get any output from `which` that means `unzip` is not installed, in which case you can install it with this command (you will be prompted for an admin password, which is your NetID password):

```
sudo apt install unzip
```

### Testing Biopython

To test that Biopython installed correctly, execute the following statement within a Python interpreter or Jupyter notebook. If you get no `ImportError` than the library is properly installed:

```
from Bio import SeqIO
```

### Testing MUSCLE

To test MUSCLE, upload the FASTA file with the coronavirus spike protein sequences you created last week and run a test alignment as so:

```
muscle -align spike-aa.faa -output spike-aa-aligned.faa
```

You should see a brief message from the MUSCLE program, and your directory should have a new file containing the aligned sequences.

### Testing NCBI Datasets

NCBI Datasets is a useful command line tool that makes it easy to download data from NCBI. Detailed documentation can be found on the [NCBI Datasets dwebsite](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/). Below I illustrate how to use this tool to download the SARS Cov2 genome.


```
datasets download virus genome accession NC_045512.2 --filename NC_045512.2.zip
unzip NC_045512.2.zip -d NC_045512.2
```

The FASTA file of the genome we downloaded can now be found in:

```
NC_045512.2/ncbi_dataset/data/genomic.fna 
```

## Calling command line tools from within Jupyter notebooks

Jupyter notebook support a number of ["magic" commands](https://ipython.readthedocs.io/en/stable/interactive/magics.html#) that change the behavior of notebook cells. One such command is `%system` which allows you to run shell commands from within a Jupyter notebook and capture the output. For example:

```
%system echo "Hello, Jupyter magic world!"
```

You can use this to run programs like MUSCLE from within Jupyter like so:

```
%system muscle -align spike-aa.faa -output spike-aa-aligned2.faa
```

You can check that it worked correctly by calling `ls`:

```
%system ls *.faa
```




## In-class Readings

Biopython has a [nice tutorial](http://biopython.org/DIST/docs/tutorial/Tutorial.html) and associated ["how-to" wiki pages](https://biopython.org/wiki/Category%3AWiki_Documentation). The sections that are relevant for the assignment below are:

- Biopython `Seq` objects: [Section 3](http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec17) and [Wiki on Bio.Seq](https://biopython.org/wiki/Seq)
  
- Biopython sequence input/output using `SeqIO`: [Section 5.1](http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec53), [Section 5.5](http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec74) and [Wiki on Bio.SeqIO](https://biopython.org/wiki/SeqIO)

- Biopython multiple sequence alignment: [Sections 6.1 to 6.5](http://biopython.org/DIST/docs/tutorial/Tutorial.html#sec80) and [Wiki on AlignIO](https://biopython.org/wiki/AlignIO)


In addition to the tutorials, you may want to keep the [Biopython API documentation](https://biopython.org/docs/latest/api/) open in a tab in your browser for reference.



## Assignment

Complete the following in a single Jupyter notebook.  For the steps involving NCBI Datasets and MUSCLE use the Jupyter `%system` command command as described above.


1. Using the NCBI Datasets CLI tool download the genomes of the following three coronaviruses:
     - Severe acute respiratory syndrome coronavirus 2 isolate Wuhan-Hu-1, complete genome, NC_045512.2
     - Bat coronavirus RaTG13, complete genome, MN996532.2
     - Middle East respiratory syndrome-related coronavirus isolate HCoV-EMC/2012, complete genome, NC_019843.3
   
2. Read each of those genomes using the SeqIO module from Biopython
3. How long is each genome? Show how to compute this from the Seq objects representing each genome.
4. Report the GC content of each genome?
   - NOTE: If you're Biopython version is < 1.80, than the function `Bio.SeqUtils.gc_fraction` illustrated in the tutorial does not exist. Instead using `Bio.SeqUtils.GC` to get the GC percentage and convert this to a fraction.
5. Extract the nucleotide sequences for the nucleocapsid protein (N) [remember to account for Python's 0-indexing]
6. Translate the nucleotide sequences into amino acid sequences using Biopython
7. Use `SeqIO` functionality to write the nucleocapsid protein amino acid sequences sequences for the three viruses into a single FASTA file
8. Align the nucleocapsid proteins using MUSCLE
9.  Read the alignment back in using AlignIO
10. Identify all the variable sites in the alignment
11. Calculate the percentage identity for the alignment
