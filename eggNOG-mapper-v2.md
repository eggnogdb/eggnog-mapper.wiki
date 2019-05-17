## Table of Content

## Overview

`eggnog-mapper` is a tool for fast functional annotation of novel sequences. It uses precomputed orthologous groups and phylogenies from the eggNOG database to transfer functional information from fine-grained orthologs only. 

Common uses of eggNOG-mapper include the annotation of novel genomes, transcriptomes or even metagenomic gene catalogs. 

The use of orthology predictions for functional annotation permits a higher precision than traditional homology searches (i.e. BLAST searches), as it avoids transferring annotations from close paralogs (duplicate genes with a higher chance of being involved in functional divergence). 

Benchmarks comparing different eggNOG-mapper options against BLAST and InterProScan [are available here](https://github.com/jhcepas/emapper-benchmark/blob/master/benchmark_analysis.ipynb).  

EggNOG-mapper is also available as a public online resource: http://eggnog-mapper.embl.de

## What's new in eggNOG-mapper v2

### v2.0.0

- Expanded database of precomputed orthology assignments, now based on eggNOG v5.0. This includes 5,090 representative genomes (4445 bacteria, 168 archaea and 477 eukaryota), as well as 2502 viral proteomes. 

- Updated functional sources (e.g. KEGG, GeneOntology)
- New columns in the output annotation file : 
```
1. query_name
2. seed eggNOG ortholog
3. seed ortholog evalue
4. seed ortholog score
5. Predicted taxonomic group
6. Predicted protein name
7. Gene Ontology terms 
8. EC number
8. KEGG_ko
9. KEGG_Pathway
10. KEGG_Module
11. KEGG_Reaction
12. KEGG_rclass
13. BRITE
14. KEGG_TC
15. CAZy 
16. BiGG Reaction
17. tax_scope: eggNOG taxonomic level used for annotation
18. eggNOG OGs 
19. bestOG (deprecated, use smallest from eggnog OGs)
20. COG Functional Category
21. eggNOG free text description
```





# Citation
```
[1] Fast genome-wide functional annotation through orthology assignment by
      eggNOG-mapper. Jaime Huerta-Cepas, Damian Szklarczyk, Lars Juhl Jensen,
      Christian von Mering and Peer Bork. Submitted (2016).

[2] eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated
      orthology resource based on 5090 organisms and 2502 viruses. Jaime
      Huerta-Cepas, Damian Szklarczyk, Davide Heller, Ana Hernández-Plaza, Sofia
      K Forslund, Helen Cook, Daniel R Mende, Ivica Letunic, Thomas Rattei, Lars
      J Jensen, Christian von Mering, Peer Bork Nucleic Acids Res. 2019 Jan 8;
      47(Database issue): D309–D314. doi: 10.1093/nar/gky1085 
```
