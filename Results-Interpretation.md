### The `[project_name].emapper.hmm_hits` file
For each query sequence, a list of significant hits to eggNOG Orthologous Groups (OGs) is reported. Each line in the file represents a hit, where evalue, bit-score, query-coverage and the sequence coordinates of the match are reported. If multiple hits exist for a given query, results are sorted by e-value.


### The `[project_name].emapper.seed_orthologs` file
each line in the file provides the best match of each query within the best Orthologous Group reported in the `[project].hits` file, evaluated by comparing PHMMER local alignments. Only one match (best e-value) is presented per query.    

### The `[project_name].emapper.annotations` file
This file provides an augmented version of the `[project].refined_hits` file, where each match is used to 1) predict fine grained orthologs from the eggNOG database space using precomputed phylogenies 2) transfer functional terms from the predicted orthologs. 

For each category of predicted orthologs:
- `Predicted gene name`: A human readable gene name usually identifying gene family or sub-family 
- `predicted Gene Ontology (GO) terms`: A list of GO terms inferred from the orthologs  
- `predicted KEGG Pathways`: A list of KEGG pathway identifiersinferred from the orthologs
- `OGs`: A list of eggNOG Orthologous Groups where the query is assigned
