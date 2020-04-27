Preparing input files for running GWideCodeML.

* **Codon alignments database**: a database of codon aligned genes will be necessary for running the GWideCodeML pipeline. Alignments must be in **fasta format**, they will have the same extension (provided by the -suffix) option and all of them must be located at the working directory (provided by the -work_dir option).  
The pipeline will take as input all the files with the provided extension located in the working directory to start performing the analyses. Every codon alignment must contain aligned sequences in fasta format and every sequences must have a same annotation rule:
Genome tag + "_" + locus tag/gene name
Genome tag: this is a unique identifier of the name of the organism and it must be the same in the species topology.
Locus tag / Gene name: gene identifier in the annotated sequenced genome.

Examples:
Codon alignment fasta file name: YDR301W.fa
Fasta identifiers:

`>LKLU_SAKL0G09834g  `
`>LTHE_KLTH0G05984g  `
`>LWAL_Kwal47.18192  `
`>SKUDCA111_G1139  `
`>SCERT73_G1241  `
`>SKUDIFO1802_G1124  `
`>SKUDZP591_G1118  `
`>SKUDCR85_G1114  `
`>SCERYPS128_G2640  `
`>SCERY9_G1313  `

GWideCodeML will take every alignment as input and create a folder in the working directory using the gene name (fasta file name without extension). Example: from YDR130W.fa will be created YDR130W/ containing files necessary for _codeml_ performance.


**Warning**: if there are files not belonging to the analyses with the same extension in the working directory, please, move them to another location. 

* **Species topology**: a species tree in NEWICK format must be provided. This tree will be unrooted and it will contain all the species analyzed in the study using the same genome tags contained in the aligned fasta files provided.
Example:

`(ZROU,(((TBLA,(TPHA,VPOL)),(((NDAI,NCAS),(KNAG,KAFR)),(((((SKUDCA111,(SKUDCR85,SKUDZP591)),SKUDIFO1802),(((SCERT73,SCERREF),(SCERYPS128,SCERY9)),SMIKIFO1815)),SUVACBS7001),CGLA))),(((LWAL,LTHE),LKLU),(KLAC,(ECYM,EGOS)))),TDEL);`

* **Branch marks file**:



