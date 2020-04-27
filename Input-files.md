# Preparing input files for running GWideCodeML.

## **Codon alignments database**.
A database of codon aligned genes will be necessary for running the GWideCodeML pipeline. Each alignment file will contain codon aligned orthologous genes corresponding to different genomes.
These files must be in **fasta format**, all of them must have the same extension (provided by the -cds) option and they must be located at the working directory (provided by the -work_dir option).  
The pipeline will take as input all the files with the provided extension located in the working directory to perform the analyses.  
The name of the genes within every alignment provided must follow the same annotation rule:
_Example:_  
Codon alignment fasta file name: _YDR301W.fa_  
Fasta identifier:
`>SKUDCR85_G1114 `

**Genome tag**: `SKUDCR85`. This is a unique identifier of the name of the organism and it must be the same in the species topology provided. All the genes analyzed annotated from this organism must have this ID.

**Locus tag**: `G1114`. This identifier distinguishes genes annotated from the same genome. The pipeline will only take into account the genome tag and the fasta file name.


GWideCodeML will take every alignment as input and create a folder in the working directory using the gene name (fasta file name without extension).  
Example: from YDR130W.fa it will be created YDR130W/ folder containing files necessary for _codeml_ performance.


**Warning**: if your working directory contains files having the same extension as the alignment files but you don't want to analyze them, please move them to another location.

## **Species topology**. 
A species tree in NEWICK format must be provided. This tree will be unrooted and it will contain all the species analyzed in the study using the same genome tags contained in the aligned fasta files provided.
Example:

`(ZROU,(((TBLA,(TPHA,VPOL)),(((NDAI,NCAS),(KNAG,KAFR)),(((((SKUDCA111,(SKUDCR85,SKUDZP591)),SKUDIFO1802),(((SCERT73,SCERREF),(SCERYPS128,SCERY9)),SMIKIFO1815)),SUVACBS7001),CGLA))),(((LWAL,LTHE),LKLU),(KLAC,(ECYM,EGOS)))),TDEL);`

## **Branch marks file**. 
When the user selects branch or branch-site model, an additional CSV text file providing the labels of the tree must be provided using the -branch option. An example of this file can be found at: 
https://github.com/lauguma/GWideCodeML/blob/master/data/branches.txt  
This CSV text file must contain all the genomes from the species tree provided followed by a number that will help the program to know the label of the different branches. All the genomes used as background species/outgroups must be indicated with a `0`. The next labels will depend on the model selected:  

- Branch model. This model allows more than one branch is marked as a foreground branch. If the user wants to mark a branch leading to a whole clade (e.g. a species branch), all the genome tags belonging to this branch must be identified in the text file with the same number starting from `1`.

- Branch-site model. GWideCodeML performs branch-site model testing only in one branch at the time. In this case, it will be only necessary to select the foreground branch by adding the number ´1´ to the genome tags belonging to this branch. Numbers up to `1` will be ignored and those genomes will be considered as outgroups. If the user wants to try branch-site model in more than one lineage we recommend repeating the same analyses by changing the branch marks file.



