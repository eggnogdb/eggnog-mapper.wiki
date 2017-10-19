The following recommendations are based on the different experiences annotating huge genomic and metagenomic datesets (>100M proteins). 

eggNOG mapper works at two phases: 1) finding seed orthologous sequences 2) expanding annotations. 1 is mainly cpu intensive, while 2 is more about disk operations. You can therefore optimize the annotation of huge files, but running each phase on different setups. 

### Phase 1. Homology searches
1) Split your input FASTA file into chunks, each containing a moderate number of sequences (1M seqs per file worked good in our tests). We usually work with FASTA files where sequences are in a single line, so splitting is very simple. 

```
split -l 2000000 -a input_file.faa input_file_chunk_
```
 
2) Use diamond mode. Each chunk can be processed independently in a computer cluster, and you can tell emapper.py not to run the annotation phase yet. This way you can parallelize diamond searches as much as you want. 

```
# generate all the commands that should be distributed in the cluster
for f in *.chunk_*; do
echo emapper.py -m diamond --no-annot --no-file-comments --cpu 16 -i $f -o $f; 
done
```

### Phase 2. annotation
Annotation needs to query data/eggnog.db intensively. This is a sqlite3 database, so it is highly recommended that file lives the fastest local disk possible. For instance, we store eggnog.db in a SSD disk from a multi core node with 20 cpus.   

3) Concatenate all chunk_*.emapper.seed_orthologs file.
```
cat *chunk_*.emapper.seed_orthologs > input_file.emapper.seed_orthologs
```

4) Run the orthologs search and annotation phase in a single multi core machine, reading from a fast disk. 
 
```
emapper.py --annotate_hits_table input.emapper.seed_orthologs --no-annot --no-file-comments -o output_file
```

voila, 

 
