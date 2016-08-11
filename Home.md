# EggNOG mapper documentation

## Overview

`eggnog-mapper` is a tool designed for fast functional annotation of proteins using precomputed eggNOG-based orthology assignments. Obvious examples include the annotation of novel genomes, transcriptomes or even metagenomic gene catalogs.

The tool can also be used for fast mapping of of sequences against custom HMM databases, but orthology refinement will not be available in that case. 

EggNOG-mapper is also use to provide an online resource for functional annotation: http://beta-eggnogdb.embl.de/#/app/seqmapper.

## Program optional parameters and result interpretation

#### Hits (orthology) refinement (disable with `emapper.py --no_refine`)
If active, eggnog-mapper will attempt to refine hits to eggNOG Orthologous Groups (OG) by finding the best matching sequence within the best scoring OG. This option is enabled by default and reduces the speed of searches considerably (~x2)

### Functional annotation (disable with `emapper.py --no_annot`)
If active, this option will retrieve annotations for both best scoring OGs and refined hits. OGs will be annotated using COG functional categories and a general functional description (when available). Refined hits, if present, will be used to 1) predict fine grained orthologs in the eggNOG database space using precomputed phylogenies 2) transfer functional terms from the predicted orthologs. 

Currrently, the following functional information is inferred from the predicted orthologs of each query sequence: 
- `predicted one-to-one orthologs`:  eggNOG sequences from up to 2031 species that are considered fine grained orthologs to the query sequence and present a one-to-one relationship with the query. 
- `predicted **not** one-to-one orthologs`: eggNOG sequences from up to 2031 species that are considered fine grained orthologs to the query sequence, but that do not have a one-to-one relationship (ie. in-paralogs involved)

For each category of predicted orthologs:
- `Predicted gene name`: A human readable gene name usually identifying gene family or sub-family 
- `predicted Gene Ontology (GO) terms`: A list of GO terms inferred from the orthologs  
- `predicted KEGG Pathways`: A list of KEGG pathway identifiersinferred from the orthologs

### FAQ
#### Why are orthologs separated by type?
One-to-one orthologs are considered more reliable for functional prediction. However, when no one-to-one orthologs are found, order fine-grained orthologs can also be used. Note that the functional terms reported for **not** one-to-one orthologs do not necessarily include the ones inferred from one-to-one orthologs  

#### What are fine grained orthologs?
While eggNOG provides groups of orthologs where in-paralogs at different levels might exist, phylogenetic analysis allows restricting the list of orthologs for a given sequence to those that where not the result of a duplication event. Basically, fine-grained orthologs refer to phylogeneticly refined orthology assignments.

 

## Results Interpretation

Running `emapper.py` or the online eggNOG-mapper service will return one or more tab delimited files, depending on the input parameters.






