## Overview

`eggnog-mapper` is a tool for _fast functional annotation of novel sequences (genes or proteins) using precomputed eggNOG-based orthology assignments_. Obvious examples include the annotation of novel genomes, transcriptomes or even metagenomic gene catalogs. The use of orthology predictions for functional annotation is considered more precise than traditional homology searches, as it avoids transferring annotations from paralogs (duplicate genes with a higher chance of being involved in functional divergence).

EggNOG-mapper is also available as a public online resource: http://beta-eggnogdb.embl.de/#/app/seqmapper.

## Basic usage
[[basic usage]]
## Results interpretation 

### The `[project].hits` file
For each query sequence, a list of significant hits to eggNOG Orthologous Groups (OGs) is reported. Each line in the file represents a hit, where evalue, bit-score, query-coverage and the sequence coordinates of the match are reported. If multiple hits exist for a given query, results are sorted by e-value.
 

### The `[project].refined_hits` file
refined hits provide the best match of each query within the best Orthologous Group reported in the `[project].hits` file, evaluated by comparing PHMMER local alignments. Only one match (best e-value) is presented per query.    

### The `[project].hits.annot` file
This file provides an augmented version of the `[project].hits` file, where each match is annotated with the COG functional categories and functional description associated to the corresponding eggNOG group. 
 
### The `[project].refined_hits.annot` file
This file provides an augmented version of the `[project].refined_hits` file, where each match is used to 1) predict fine grained orthologs from the eggNOG database space using precomputed phylogenies 2) transfer functional terms from the predicted orthologs. 

Currrently, the following functional information is inferred from the predicted orthologs of each query sequence: 
- `predicted one-to-one orthologs`:  eggNOG sequences from up to 2031 species that are considered fine grained orthologs to the query sequence and present a one-to-one relationship with the query. 
- `predicted **not** one-to-one orthologs`: eggNOG sequences from up to 2031 species that are considered fine grained orthologs to the query sequence, but that do not have a one-to-one relationship (ie. in-paralogs involved)

For each category of predicted orthologs:
- `Predicted gene name`: A human readable gene name usually identifying gene family or sub-family 
- `predicted Gene Ontology (GO) terms`: A list of GO terms inferred from the orthologs  
- `predicted KEGG Pathways`: A list of KEGG pathway identifiersinferred from the orthologs



### FAQ

#### Why are predictions separated by orthology type?
One-to-one orthologs are considered more reliable for functional prediction. However, when no one-to-one orthologs are found, order fine-grained orthologs can also be used. Note that the functional terms reported for **not** one-to-one orthologs do not necessarily include the ones inferred from one-to-one orthologs  

#### What are fine grained orthologs?
While eggNOG provides groups of orthologs where in-paralogs at different levels might exist, phylogenetic analysis allows restricting the list of orthologs for a given sequence to those that where not the result of a duplication event. Basically, fine-grained orthologs refer to phylogeneticly refined orthology assignments.



## Optional arguments
#### Hits (orthology) refinement (disable with `emapper.py --no_refine`)
If active, eggnog-mapper will attempt to refine hits to eggNOG Orthologous Groups (OG) by finding the best matching sequence within the best scoring OG. This option is enabled by default and reduces the speed of searches considerably (~x2)

### Functional annotation (disable with `emapper.py --no_annot`)
If active, this option will retrieve annotations for both best scoring OGs and refined hits. OGs will be annotated using COG functional categories and a general functional description (when available). Refined hits, if present, will be used to 1) predict fine grained orthologs in the eggNOG database space using precomputed phylogenies 2) transfer functional terms from the predicted orthologs. 


## Results Interpretation

Running `emapper.py` or the online eggNOG-mapper service will return one or more tab delimited files, depending on the input parameters.





# Citation

eggNOG 4.5: a hierarchical orthology framework with improved functional annotations for eukaryotic, prokaryotic and viral sequences.
Jaime Huerta-Cepas, Damian Szklarczyk, Kristoffer Forslund, Helen Cook, Davide Heller, Mathias C. Walter, Thomas Rattei, Daniel R. Mende, Shinichi Sunagawa, Michael Kuhn, Lars Juhl Jensen, Christian von Mering, and Peer Bork.
Nucl. Acids Res. (04 January 2016) 44 (D1): D286-D293. doi: 10.1093/nar/gkv1248

