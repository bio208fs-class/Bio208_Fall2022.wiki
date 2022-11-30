## Learning goals

* Learn the the key ideas behind pairwise sequence alignment
* Carry out sequence alignments of coronavirus spike protein sequences


## Slides

* [Sequence alignment, part 01](https://raw.githubusercontent.com/bio208fs-class/Bio208_Fall2022/main/bio208-sequence-alignment-partI.pdf)

* [Notes on Needleman-Wunsch Algorithm](https://raw.githubusercontent.com/bio208fs-class/Bio208_Fall2022/main/Needleman-Wunsch.pdf)


## Assignment


* Download and install Jalview (https://www.jalview.org/), a free program for sequence alignment and visualization

* Using NCBI, find the genome sequencing following coronaviruses and download FASTA files for representing the  nucleotide and amino acid sequences of the Spike (S) protein for each. Make sure to record accession IDs for the sequences you use:
 
  - SARS-CoV-2 Wuhan-Hu-1 (SARS-CoV-2 reference genome)
  - Bat coronavirus RaTG13

* Create FASTA files for the nucleotide and protein sequences of the Spike proteins by combining the sequences from the two coronaviruses into a single files. That is you should have one FASTA file with the Spike nucleotide sequences for both coronaviruses and one FASTA file with the the amino acid sequences for the two coronaviruses.

* Using Jalview create pairwise alignments (see the `Calculate > Pairwise Alignment` menu item) of the Spike protein nucleotide and amino acid sequences, and save the alignments you created as new FASTA files.

* What is the percent identity for the nucleotide and amino acid sequence alignments? Describe how you arrived at these values.

* Compare your amino acid alignments to Fig 3 of the Hu et al. paper given below:

    Hu, B., Guo, H., Zhou, P. et al. Characteristics of SARS-CoV-2 and COVID-19. Nat Rev Microbiol 19, 141–154 (2021). https://doi.org/10.1038/s41579-020-00459-7

    - Hu et al Fig 3 identifies key domains in the spike protein. Of particular interest is the Receptor Binding Domain (RBD), that part of the spike protein that interacts with the mammalian ACE2 receptor. 
  
    -  What coordinates of your amino acid sequence alignment correspond to the RBD as given by Hu et al?  
    
    -  What is the percent identity of the amino acid alignment in the RBD? Is this very different than the global identity you calculated for the entire protein?

* Submit your unaligned and aligned FASTA files and answers to the questions above on Sakai


