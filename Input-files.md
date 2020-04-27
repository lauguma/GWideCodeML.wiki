Preparing input files for running GWideCodeML.

* **Codon alignments database**: a database of codon aligned genes will be necessary for running the GWideCodeML pipeline. Each alignment file will contain codon aligned orthologous genes corresponding to different genomes.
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

* **Species topology**: a species tree in NEWICK format must be provided. This tree will be unrooted and it will contain all the species analyzed in the study using the same genome tags contained in the aligned fasta files provided.
Example:

`(ZROU,(((TBLA,(TPHA,VPOL)),(((NDAI,NCAS),(KNAG,KAFR)),(((((SKUDCA111,(SKUDCR85,SKUDZP591)),SKUDIFO1802),(((SCERT73,SCERREF),(SCERYPS128,SCERY9)),SMIKIFO1815)),SUVACBS7001),CGLA))),(((LWAL,LTHE),LKLU),(KLAC,(ECYM,EGOS)))),TDEL);`

* **Branch marks file**: when the user selects branch or branch-site model, an additional text file providing the labels of the tree must be provided using the -branch option. An example of this file can be found at: 
https://github.com/lauguma/GWideCodeML/blob/master/data/branches.txt



