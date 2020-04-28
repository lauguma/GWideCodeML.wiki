Options for GWideCodeML performance.

Type `GWideCodeML.py` -h in the terminal to see the options:



`usage: GWideCodeML.py [-h] [-tree SPP_TREE] [-work_dir WD] [-cds SUFFIX]`
                      `[-p THREADS] [-model MODE] [-branch MARK] [-no_lrt]`
                      `[-omin MIN_OUT] [-cmin MIN_CLADE]`

`Parameters for GWideCodeml performance`

`optional arguments:`
  `-h, --help       show this help message and exit`
  `-p THREADS       number of threads`
  `-model MODE      model testing`
  `-branch MARK     text file containing species of the branch of interest`
  `-no_lrt`
  `-omin MIN_OUT    min nr. of outgroup spp`
  `-cmin MIN_CLADE  min nr. of clade spp`

`required arguments:`
  `-tree SPP_TREE   species tree in newick format`
  `-work_dir WD     working_dir`
  `-cds SUFFIX      codon alignment files extension`
