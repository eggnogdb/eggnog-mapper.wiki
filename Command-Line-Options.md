	usage: emapper.py [-h] [--guessdb] [--database] [--dbtype {hmmdb,seqdb}]
		          [--data_dir] [--qtype {hmm,seq}] [--tax_scope]
		          [--target_orthologs {one2one,many2one,one2many,many2many,all}]
		          [--excluded_taxa]
		          [--go_evidence {experimental,non-electronic}]
		          [--hmm_maxhits] [--hmm_evalue] [--hmm_score]
		          [--hmm_maxseqlen] [--hmm_qcov] [--Z] [--dmnd_db DMND_DB]
		          [--matrix {BLOSUM62,BLOSUM90,BLOSUM80,BLOSUM50,BLOSUM45,PAM250,PAM70,PAM30}]
		          [--gapopen GAPOPEN] [--gapextend GAPEXTEND]
		          [--seed_ortholog_evalue] [--seed_ortholog_score] [--output]
		          [--resume] [--override] [--no_refine] [--no_annot]
		          [--no_search] [--report_orthologs] [--scratch_dir]
		          [--output_dir] [--temp_dir] [--no_file_comments]
		          [--keep_mapping_files] [-m {hmmer,diamond}] [-i]
		          [--translate] [--servermode] [--usemem] [--cpu]
		          [--annotate_hits_table] [--version]

	optional arguments:
	  -h, --help            show this help message and exit
	  --version

	Target HMM Database Options:
	  --guessdb             guess eggnog db based on the provided taxid
	  --database , -d       specify the target database for sequence searches.
		                Choose among: euk,bact,arch, host:port, or a local
		                hmmpressed database
	  --dbtype {hmmdb,seqdb}
	  --data_dir            Directory to use for DATA_PATH.
	  --qtype {hmm,seq}

	Annotation Options:
	  --tax_scope           Fix the taxonomic scope used for annotation, so only
		                orthologs from a particular clade are used for
		                functional transfer. By default, this is automatically
		                adjusted for every query sequence.
	  --target_orthologs {one2one,many2one,one2many,many2many,all}
		                defines what type of orthologs should be used for
		                functional transfer
	  --excluded_taxa       (for debugging and benchmark purposes)
	  --go_evidence {experimental,non-electronic}
		                Defines what type of GO terms should be used for
		                annotation:experimental = Use only terms inferred from
		                experimental evidencenon-electronic = Use only non-
		                electronically curated terms

	HMM search_options:
	  --hmm_maxhits         Max number of hits to report. Default=1
	  --hmm_evalue          E-value threshold. Default=0.001
	  --hmm_score           Bit score threshold. Default=20
	  --hmm_maxseqlen       Ignore query sequences larger than `maxseqlen`.
		                Default=5000
	  --hmm_qcov            min query coverage (from 0 to 1). Default=(disabled)
	  --Z                   Fixed database size used in phmmer/hmmscan (allows
		                comparing e-values among databases).
		                Default=40,000,000

	diamond search_options:
	  --dmnd_db DMND_DB     Path to DIAMOND-compatible database
	  --matrix {BLOSUM62,BLOSUM90,BLOSUM80,BLOSUM50,BLOSUM45,PAM250,PAM70,PAM30}
		                Scoring matrix
	  --gapopen GAPOPEN     Gap open penalty
	  --gapextend GAPEXTEND
		                Gap extend penalty

	Seed ortholog search option:
	  --seed_ortholog_evalue 
		                Min E-value expected when searching for seed eggNOG
		                ortholog. Applies to phmmer/diamond searches. Queries
		                not having a significant seed orthologs will not be
		                annotated. Default=0.001
	  --seed_ortholog_score 
		                Min bit score expected when searching for seed eggNOG
		                ortholog. Applies to phmmer/diamond searches. Queries
		                not having a significant seed orthologs will not be
		                annotated. Default=60

	Output options:
	  --output , -o         base name for output files
	  --resume              Resumes a previous execution skipping reported hits in
		                the output file.
	  --override            Overwrites output files if they exist.
	  --no_refine           Skip hit refinement, reporting only HMM hits.
	  --no_annot            Skip functional annotation, reporting only hits
	  --no_search           Skip HMM search mapping. Use existing hits file
	  --report_orthologs    The list of orthologs used for functional transferred
		                are dumped into a separate file
	  --scratch_dir         Write output files in a temporary scratch dir, move
		                them to final the final output dir when finished.
		                Speed up large computations using network file
		                systems.
	  --output_dir          Where output files should be written
	  --temp_dir            Where temporary files are created. Better if this is a
		                local disk.
	  --no_file_comments    No header lines nor stats are included in the output
		                files
	  --keep_mapping_files  Do not delete temporary mapping files used for
		                annotation (i.e. HMMER and DIAMOND search outputs)

	Execution options:
	  -m {hmmer,diamond}    Default:hmmer
	  -i                    Computes annotations for the provided FASTA file
	  --translate           Assume sequences are genes instead of proteins
	  --servermode          Loads target database in memory and keeps running in
		                server mode, so another instance of eggnog-mapper can
		                connect to this sever. Auto turns on the --usemem flag
	  --usemem              If a local hmmpressed database is provided as target
		                using --db, this flag will allocate the whole database
		                in memory using hmmpgmd. Database will be unloaded
		                after execution.
	  --cpu 
	  --annotate_hits_table 
		                Annotatate TSV formatted table of query->hits. 4
		                fields required: query, hit, evalue, score. Implies
		                --no_search and --no_refine.