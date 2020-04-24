CodeML is a program contained in the PAML package and it is based on maximum likelihood methods. This program can estimate various parameters on a codon alignment such as dN/dS ratio based on predefined topology. This ratio is a measure of natural selection acting on a protein. 

CodeML allows for different codon models and assumptions.

If you are not familiar with analyses implemented in the PAML package we highly recommend to check out its manual (http://abacus.gene.ucl.ac.uk/software/pamlDOC.pdf) before running this pipeline. 

* **Branch models:** These models are useful for detecting positive selection acting on one particular lineage (branch) from the topology provided.

| Parameter | Null hypothesis | Alternative hypothesis |
| :---: | :---: | :---: |
| model  | 0 | 2 |
| NSites | 0 | 0 |
| fix_omega | 0 | 0 |
| omega  | .4 | .4 |
| ncatG  | 3 | 3 |

* **Site models:** These models allow estimation of different dN/dS among different sites within the same codon alignment provided assuming that selective pressure may not be acting at the same level along the whole protein.

| Parameter | Null hypothesis | Alternative hypothesis |
| :---: | :---: | :---: |
| model  | 0 | 0 |
| NSites | 2 | 1 |
| fix_omega | 0 | 0 |
| omega  | .4 | .4 |
| ncatG  | 3 | 3 |  

* **Branch-site models:** Under these models dN/dS ratio can vary among different sites in the same coding sequence and among different lineages of the topology provided. 

| Parameter | Null hypothesis | Alternative hypothesis |
| :---: | :---: | :---: |
| model  | 2 | 2 |
| NSites | 2 | 2 |
| fix_omega | 1 | 0 |
| omega  | 1 | .4 |
| ncatG  | 3 | 3 |

