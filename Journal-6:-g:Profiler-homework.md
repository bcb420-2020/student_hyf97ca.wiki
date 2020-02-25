Start date: 2020-02-25 Estimated time required: 15 min

### What is the top term returned in each data source?

GO biological process: immune response
Reactome: Immune System
WikiPathways: TYROBP Causal Network

### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO biological process: immune response (2286 T out of 17847 U)
Reactome: Immune System (2146 T out of 10565 U)
WikiPathways: TYROBP Causal Network (61 T out of 6507 U)

### How many genes from our query are found in the above genesets?

GO biological process: immune response (280 T⋂Q)
Reactome: Immune System (217 T⋂Q)
WikiPathways: TYROBP Causal Network (61 T⋂Q)

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

GO biological process: response to interferon-gamma
Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
WP: unchanged

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Assuming high-grade serous carcinoma, after googling, TCGA (2011) states the following 4 expression subtypes:
mesenchymal, immunoreactive, proliferative, and differentiated.
Immunoreactive has immune linguistic root so therefore it makes the most sense out of these 4, considering top term is immune response.

### Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

Yes: Only in GO:BP. response to stimulus, response to stress.

Correction: Apparently not...

Total time used: 10 min

This was finished faster than expected.

References:
Cancer Genome Atlas Research Network (2011). Integrated genomic analyses of ovarian carcinoma. Nature, 474(7353), 609–615. https://doi.org/10.1038/nature10166