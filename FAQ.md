## Frequently Asked Questions

* **Why GWideCodeML was created?**

The aim of this package is to facilitate running _codeml_ in a genome-wide framework. 
When annotating whole-genome sequences and identifying orthologs among different species it is very common to have multiple common orthologs that are present in all species while missing in others. This could be due because of a differential loss/conservation of orthologs in the species during their evolution. Differences in the quality of sequenced genomes might also cause that some of the orthologs are missing because they can't be annotated. 
_Codeml_ is a program from the PAML package, based on maximum likelihood, and it is the gold standard in evolutionary biology studies for identifying positive selection events in genomic sequences. However, using _codeml_ in a genome-wide project can be challenging. Therefore, the aim of GWideCodeML is to facilitate the use of GWideCodeML in a set of genes, especially if not all the orthologs to be analyzed are conserved in all the species. 

* **Why GWideCodeml is not appropriate for analyzing duplicates (e.g. paralogs)?**

We have decided not to allow duplicates for multiple reasons. 
1. This package aims to be used to detect positive selection acting on branches leading to particular lineages or clades and therefore, the branch of interest are composed of different species/strains/individuals. A duplication event occurred at the tip of the tree should not influence the analysis when the studied branch is an internal one. 
2. When multiple duplications occurred in a large family of proteins it is extremely hard to determine where the duplication had occurred.  
3. In cases of duplication events involving a large number of genes such as a hybridization event, it is possible to analyze the data using our workflow. To do that, we recommend the users to name their duplicated orthologs with two different labels and treat them as if they were two different species located in different branches of the species tree. 

* **Why using a species tree instead of creating a species tree per gene analyzed?**

When looking for positive selection it is important to have a correct topology, however, both species and gene trees might have their problems. On one hand, in the case of gene trees, incorrect topology can occur due to a long branch attraction effect and natural variation between genes due to the stochastic nature of mutations (Castreana 2007, Jeffroy et al. 2006, Rokas and Carroll 2006). On the other hand, occurrences of horizontal gene transfer will result in the species topology being incorrect. GWideCodeML uses the species tree but with the option (_-gene_tree_), the package can flag the genes where the conservation of the taxa in the studied clade is not the same in the species and gene topology.
There are two reasons for pruning the topology instead of re-estimating a gene tree for each orthologous group. One, it is a lot quicker to prune the species tree than re-estimating the tree and second, re-estimating the tree for each orthologous genes does not guarantee that the topology is correct. It will be highly depending on long-branch attraction and the natural variation between genes due to the stochastic nature of mutations. This can be a problem, especially in shorter genes. In general, species trees are more robust than gene trees because they are reconstructed from a set of gene trees instead of one single gene tree.
However, we have implemented an option which allows checking for consistencies between the gene and the species tree in the foreground-branch (branch of interest) and reports it back to the user in case the species/individuals marked within that branch are not monophyletic. This will allow the user to determine if the species tree might be incorrect due to HGT, introgressions, hybridization processes...

### **References**

Castresana J., 2007 Topological variation in single-gene phylogenetic trees. Genome Biol. 8(6):216.


Jeffroy O, Brinkmann H, Delsuc F, Philippe H, 2006 Phylogenomics: the beginning of incongruence?. Trends Genet. 22: 225-231.


Rokas A, Carroll SB, 2006 Bushes in the tree of life. PLoS Biol. 4(11):e352.

