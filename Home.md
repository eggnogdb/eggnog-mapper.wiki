# EggNOG mapper documentation

## Description

`eggnog-mapper` is a tool designed for fast functional annotation of proteins using precomputed eggNOG-based orthology assignments. Obvious examples include the annotation of novel genomes, transcriptomes or even metagenomic gene catalogs.

The tool can also be used for fast mapping of of sequences against custom HMM databases, but orthology refinement will not be available in that case. 

EggNOG-mapper is also use to provide an online resource for functional annotation: http://beta-eggnogdb.embl.de/#/app/seqmapper.

## Optional parameters

#### Hits (orthology) refinement (disable with `--no_refine`
#### Hits annotation (disable with `--no_annot`))


## Results Interpretation

Running `emapper.py` or the online eggNOG-mapper service will return one or more tab delimited files, depending on the input parameters.






