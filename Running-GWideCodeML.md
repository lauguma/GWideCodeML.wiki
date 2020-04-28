Options for GWideCodeML performance.

Type `GWideCodeML.py` -h in the terminal to see the options:


```
usage: GWideCodeML.py [-h] [-tree SPP_TREE] [-work_dir WD] [-cds SUFFIX]
                      [-p THREADS] [-model MODE] [-branch MARK] [-no_lrt]
                      [-omin MIN_OUT] [-cmin MIN_CLADE]

Parameters for GWideCodeml performance

optional arguments:
  -h, --help       show this help message and exit
  -p THREADS       number of threads
  -model MODE      model testing
  -branch MARK     text file containing species of the branch of interest
  -no_lrt
  -omin MIN_OUT    min nr. of outgroup spp
  -cmin MIN_CLADE  min nr. of clade spp

required arguments:
  -tree SPP_TREE   species tree in newick format
  -work_dir WD     working_dir
  -cds SUFFIX      codon alignment files extension
```
Please, visit INPUT files section for more information about the format of the files needed before running the pipeline.

* **Required arguments**

-tree: name of the tree file in NEWICK format.  

-work_dir: name of the working directory. This directory must contain cds alignments. In this directory will be created output files necessary for _codeml_ performance.  

-cds: extension of the CDS aligned fasta files. Examples: (.fasta,.fas,.fna,.fa)  


* **Optional arguments**

-p: maximum number of threads to be used. The pipeline allows for parallelization when running _codeml_ on the set of genes.  

-model: model to be tested on the dataset (please, go to Model Selection section for more information). SM: site model, BM: branch model, BS: branch-site model.  

-branch: CSV text file indicating branch label information.  

-no_lrt: the pipeline will stop when codeml finishes without performing Likelihood Ratio Tests. This option allow the user to analyze the results by their own.  

-omin: minimum number of outgroup sequences necessary for running _codeml_ on a particular gene. For using this option it is also necessary to provide a file about branch label information by using -branch option. This option allows the user to filter out genes having less than this number of outgroup sequences. The pipeline considers outgroup sequence all sequences whose genome tag is followed by a `0` in the branch labels text file.

-cmin: minimum number of clade-of-interest sequences necessary for running _codeml_ on a particular gene. For using this option it is also necessary to provide a file about branch label information by using -branch option. This option allows the user to filter out genes having less than this number of sequences belonging to any clade-of-interest. The pipeline considers clade-of-interest sequence all sequences whose genome tag is followed by `1` in the branch labels text file.

*Note: keep in mind that if -omin/-cmin values are not provided, the pipeline will read all fasta files and prune the species tree until the sequences are the same in both files.



