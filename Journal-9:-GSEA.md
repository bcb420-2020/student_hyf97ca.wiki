Start date: 2020-02-25 Estimated time required: 15 min not including time taken to install and run GSEA analysis

#### Explain the reasons for using each of the above parameters.

##### mesenchymal vs immuno rank file
We use this file so we have a ranked list to do stuff with.

##### genesets from the baderlab geneset collection from February 1, 2020 containing GO biological process, no IEA and pathways.
We use these genesets to do statistical analysis to see if our genes are overrepresented in them.

##### maximum geneset size of 200
The genesets we are checking can have at most 200 genes in them.

##### minimum geneset size of 15
The genesets we are checking must have at least 15 genes in them.

##### gene set permutation
How many permutations to do the step where random labels are assigned to samples, genes reordered, enrichment score computed

#### What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

#### What is its pvalue, ES, NES and FDR associated with it.

#### How many genes in its leading edge?

#### What is the top gene associated with this geneset.

Mesenchymal:
HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

pvalue: 0.000

ES: 0.86

NES: 2.63

FDR:  0.000

\# in Leading edge: 110

top gene: FBN1

Immunoreactive:
HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

pvalue: 0.000

ES: -0.86

NES: -3.06

DR:  0.000

\# in Leading edge: 68

top gene: PSMB9

Total time used: 15 min
