**1. What sort of data is it? What sort of information does it offer us?**

The goal of GENCODE is to identify all functional elements in the human genome. It offers feature type, location, a variety of tags (is it the representative transcript? does it not start with ATG? etc), gene type (what kind of RNA does it encode for, if any?), status (machine generated? manual curation?) and mappings to a variety of identifiers. GENCODE also has mouse annotation datasets.

**2. When and where was it published? Was it published?**

GENCODE has a lot of associated publications. The earliest paper listed on the website was published in 2006 in _Genome Biology_. The reference publication is the following:

```
GENCODE reference annotation for the human and mouse genomes.
Frankish A, Diekhans M, Ferreira AM, Johnson R, Jungreis I, Loveland J, Mudge JM, Sisu C, Wright J, Armstrong J, Barnes I, Berry A, Bignell A, Carbonell Sala S, Chrast J, Cunningham F, Di Domenico T, Donaldson S, Fiddes IT, García Girón C, Gonzalez JM, Grego T, Hardy M, Hourlier T, Hunt T, Izuogu OG, Lagarde J, Martin FJ, Martínez L, Mohanan S, Muir P, Navarro FCP, Parker A, Pei B, Pozo F, Ruffier M, Schmitt BM, Stapleton E, Suner MM, Sycheva I, Uszczynska-Ratajczak B, Xu J, Yates A, Zerbino D, Zhang Y, Aken B, Choudhary JS, Gerstein M, Guigó R, Hubbard TJP, Kellis M, Paten B, Reymond A, Tress ML, Flicek P.

Nucleic Acids Res 2018 : Oct24

PUBMED: 30357393; DOI: 10.1093/nar/gky955
```

**3. Is this annotation set updated regularly or is it a static source?**

This annotation dataset has stable reference releases updated every few years and non-reference releases updated irregularly with several months in between releases.

**4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

The [GENCODE data access](https://www.gencodegenes.org/pages/data_access.html) link lists web servers, ftp servers, and several mirrors where the datasets or specific releases can be downloaded.


**5. How is the data formatted and released? Does it exist in some sort of standard file format?**

The comprehensive dataset is formatted as GTF/GFF3 (as standard for annotation data sets).
There are alternate datasets also in GTF/GFF3, FASTA datasets for sequences, and plain text whitespace delimited files for metadata.

**6. What identifiers are associated with these annotations?**

ENSEMBL gene id, transcript id and protein id, HGNC symbols, CCDS id, HAVANA gene id and transcript id, pseudogene or ontology id