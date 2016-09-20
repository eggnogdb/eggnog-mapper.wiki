
# Advance usage

## Speeding up annotation using memory based multi-threaded based searches.

If only one input file is going to be annotated, simply use the `--usemem` and
`--cpu XX` options. For instance: 

```
python emapper.py -i test/polb.fa --output polb_pfam -d pfam/pfam.hmm --usemem --cpu 10
``` 

If you are planning to use the same database for annotating multiple files, you
can start eggnog-mapper in server mode (this will load the target database in
memory and keep it there until stopped). Then you can use another eggnog-mapper
instance to connect to the server. For instance, 

In terminal 1, execute:

```
python emapper.py -d arch --cpu 10 --servermode
```

This will load the memory and give you the address to connect to the
database. Then, in a different terminal, execute:

```
python emapper.py -d arch:localhost:51600 -i test/polb.fa -o polb_arch
```


## Mapping to custom databases

You can also provide a custom hmmpressed HMMR3 database. For this, just provide
the path and base name of the database (removing the `.h3f` like extension).

```
python emapper.py -i test/polb.fa --output polb_pfam -d pfam/pfam.hmm
```
