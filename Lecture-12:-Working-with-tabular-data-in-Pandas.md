## Learning goals

* Learn how to work with tabular data using a Python library called Pandas
* Learn how to use Pandas to generate visualizations and summary statistics 

## Lecture materials


* [Jupyter Notebook: Introduction to Pandas](https://github.com/bio208fs-class/Bio208_Fall2022/blob/main/Intro-Pandas.ipynb) 

## Data

* [example-table.tsv](https://github.com/bio208fs-class/Bio208_Fall2022/raw/main/data/example-table.tsv)
* [SGD_features.tsv](https://raw.githubusercontent.com/bio208fs-class/Bio208_Fall2022/main/data/SGD_features.tsv)
* [chromosome_length.tsv](https://raw.githubusercontent.com/bio208fs-class/Bio208_Fall2022/main/data/chromosome_length.tsv)


## Assignment

Using the data from `SGD_features.tsv` show how to compute answers to the following questions in Python. Submit you answers in the form of a Jupyter notebook.

1. How many transposable element (TE) genes are annotated in the S. cerevisiae reference genome?
2. What are the lengths of the shortest and longest TEs?  What is the average TE length?
3. Draw a plot illustrating the position of TEs across the yeast genome.
4. Show how to compute which chromosome has the most TEs. 
5. What is a transposable element?  Include a citation to an appropriate reference.
6. In yeast, "Sporulation" refers to the process of meiosis and packaging the meiotic products into spores. How many ORFs contain the phrase "sporulation"  in their `Description` column? Does your count change if you account for differences in capitalization of the phrase? Can you write your code in a way as to insure you get a consistent answer regardless of capitalization?
7. Generate a plot showing the relationship between chromosome length (x-axis) and the number of annotated ORFs (y-axis) for the 16 nuclear chromosomes in the yeast genome (the "chromosome" designated 17 in `SGD_features.tsv` is the mitochondrial genome).
