## Frequently Asked Questions

* **Why GWideCodeml is not appropriate for analyzing duplicates (e.g. paralogs)?**



* **Why using a species tree instead of creating a species tree per gene analyzed?**

When looking for positive selection it is important to have a correct topology, however, both species and gene trees might have their problems. On one hand, in the case of gene trees, incorrect topology can occur due to a long branch attraction effect and natural variation between genes due to the stochastic nature of mutations (Castreana 2007, Jeffroy et al. 2006, Rokas and Carroll 2006). On the other hand, occurrences of horizontal gene transfer will result in the species topology being incorrect. GWideCodeML uses the species tree but with the option (_-gene_tree_), the package can flag the genes where the conservation of the taxa in the studied clade is not the same in the species and gene topology.
There are two reasons for pruning the topology instead of re-estimating a gene tree for each orthologous group. One, it is a lot quicker to prune the species tree than re-estimating the tree and second, re-estimating the tree for each orthologous genes does not guarantee that the topology is correct. It will be highly depending on long-branch attraction and the natural variation between genes due to the stochastic nature of mutations. This can be a problem, especially in shorter genes. In general, species trees are more robust than gene trees because they are reconstructed from a set of gene trees instead of one single gene tree.
However, we have implemented an option which allows checking for consistencies between the gene and the species tree in the foreground-branch (branch of interest) and reports it back to the user in case the species/individuals marked within that branch are not monophyletic. This will allow the user to determine if the species tree might be incorrect due to HGT, introgressions, hybridization processes...

### **References**
