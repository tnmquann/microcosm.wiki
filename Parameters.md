### Table of Contents
- [Table of Contents](#table-of-contents)
- [Input/Output options ](#inputoutput-options-)
- [Resource options ](#resource-options-)
- [Preprocess subworkflow ](#preprocess-subworkflow-)
- [Read-based subworkflow ](#read-based-subworkflow-)
  - [Read-based taxonomic profiling ](#read-based-taxonomic-profiling-)
  - [Read-based profiler choice and sylph ](#read-based-profiler-choice-and-sylph-)
  - [Read-based post-processing ](#read-based-post-processing-)
  - [Read-based ARGs analysis ](#read-based-args-analysis-)
- [Assembly-based sub-workflow ](#assembly-based-sub-workflow-)
  - [Assembly options ](#assembly-options-)
  - [Contig analysis options ](#contig-analysis-options-)
  - [Binning options ](#binning-options-)
  - [Bin quality control options ](#bin-quality-control-options-)
  - [Bin annotation options ](#bin-annotation-options-)
  - [Bin classification options ](#bin-classification-options-)
- [Bacterial genome analysis ](#bacterial-genome-analysis-)
- [MultiQC report ](#multiqc-report-)
- [Other options ](#other-options-)

---

### Input/Output options <a name="input-output-options"></a>

Define where the pipeline should find input data and save output data.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `input` | &bull; Path to input CSV file containing sample information or directory containing FASTQ files.<br>&bull; See [input specifications](https://github.com/tnmquann/microcosm/wiki/Usage#input-specifications-) for details. | `string` | `null` |
| `outdir` | The output directory where results will be saved. | `string` | `./results` |
| `input_format` | Format of input files. Can be either `csv` or `directory`. | `string` | `csv` |
| `publish_dir_mode` | &bull; Method used to save pipeline results to output directory.<br>&bull; Available options: `symlink`, `rellink`, `link`, `copy`, `copyNoFollow`, `move`. | `string` | `copy` |
| `assembly_input` | Path to CSV file containing pre-computed assemblies (optional). Skips preprocessing and assembly steps. Required columns: sample_id, run_id, group, assembler, fasta.<br>&bull; When supplied, only binning and downstream workflows are run. Must be used with --input_format csv. Reads must also be provided via --input parameter | `string` | `null` |
| `genome_input` | Standalone genome CSV for bacterial downstream analysis. Required headers: sample_id,fasta. Optional headers: run_id,group,assembler,lineage.<br>&bull; Rows with a valid GTDB-style lineage bypass classification. Rows with blank lineage are classified through BIN_CLASSIFICATION and need its database inputs (--sourmash_database and --sourmash_taxonomy_csv, or --bin_classifier gtdbtk with --gtdbtk_db). This input is mutually exclusive with --input and --assembly_input. | `string` | `null` |

### Resource options <a name="resource-options"></a>

Upper limits applied to every process through Nextflow `process.resourceLimits` (since 2.0.0; the old `*_max_cpu`, `*_max_mem` and `*_max_time` parameters were removed). A task asking for more is capped to these values.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `max_cpus` | Maximum number of CPUs that can be requested for any process. | `integer` | `25` |
| `max_memory` | Maximum memory allocation that can be requested for any process. | `string` | `120.GB` |
| `max_time` | Maximum time limit that can be requested for any process. | `string` | `24.h` |

Per-process requests come from the resource labels in `conf/base.config` and grow with each retry (`task.attempt`, up to 3 retries):

| Label | CPUs | Memory | Time |
| :--- | :--- | :--- | :--- |
| `process_single` | 1 | 6 GB | 4 h |
| `process_low` | 4 | 12 GB | 4 h |
| `process_medium` | 12 | 60 GB | 16 h |
| `process_high` | 25 | 120 GB | 24 h |
| `process_long` | - | - | 72 h |
| `process_high_memory` | - | 256 GB | - |

To change the resources of one tool, use a custom config with `-c`, for example `process { withName: 'GTDBTK_CLASSIFYWF' { memory = 128.GB } }`.

### Preprocess subworkflow <a name="preprocess-subworkflow"></a>

Options for the preprocess subworkflow, including QC, host removal, remove adapters and trimming.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| **fastp (QC)** | | | |
| `fastp_adapter_fasta` | Path to adapter FASTA file for fastp. | `string` | `null` |
| `fastp_save_trimmed_fail` | Save reads that failed trimming. | `boolean` | `false` |
| `fastp_save_merged` | Save merged paired-end reads. | `boolean` | `false` |
| **hostile (host removal)** | | | |
| `hostile_reference` | Directory containing hostile reference files. | `string` | `null` |
| `hostile_index` | Name of the hostile index to use. | `string` | `human-t2t-hla` |
| `hostile_ref_name` | Reference name for hostile. | `string` | `human-t2t-hla` |
| `hostile_fetch_args` | Additional arguments for hostile fetch command. | `string` | `null` |
| `hostile_clean_args` | Additional arguments for hostile clean command. | `string` | `--debug` |

### Read-based subworkflow <a name="read-based-subworkflow"></a>

#### Read-based taxonomic profiling <a name="read-based-taxonomic-profiling"></a>

Options for the read-based taxonomic profiling.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `enable_readbase` | Run the read-based profiling subworkflow instead of assembly-based. | `boolean` | `false` |
| **sourmash & YACHT** | | | |
| `sourmash_database` | &bull; Path to sourmash database (.rocksdb, .zip, or directory).<br>&bull; The pipeline supports using multiple databases separated by commas (Example: `--sourmash_database "/path/to/db1.zip,/path/to/db2.zip"`).<br>&bull; See [here](https://github.com/tnmquann/microcosm/wiki/Installation#2-sourmash) for instructions on preparing the database. | `string` | `null` |
| `sourmash_taxonomy_csv` | &bull; Path to taxonomy lineages CSV file for sourmash.<br>&bull; You can download these files (identified by the `.lineages.csv` extension) from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/).<br>&bull; The pipeline supports using multiple taxonomy lineages CSV files separated by commas, one per database (Example: `--sourmash_taxonomy_csv "/path/to/tax1.csv,/path/to/tax2.csv"`). | `string` | `null` |
| `sourmash_ksize` | k-mer size for sourmash sketching. | `integer` | `31` |
| `sourmash_thresholdbp` | &bull; Threshold in base pairs for sourmash gather.<br>&bull; See [here](https://github.com/sourmash-bio/sourmash/issues/995) for usage details. | `integer` | `50000` |
| `sourmash_output_format` | &bull; sourmash output format.<br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/command-line.html#id17) for usage details.<br>&bull; Currently, the pipeline best supports the `csv_summary` format. | `string` | `csv_summary` |
| `sourmash_profile` | &bull; sourmash sketch profile.<br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/sourmash-sketch.html#id13) for usage details. | `string` | `dna,k=31,k=51,scaled=1000,abund` |
| `yacht_database` | Path to YACHT database JSON configuration file. | `string` | `null` |
| `yacht_ksize` | k-mer size for YACHT analysis (must match `sourmash_ksize`). | `integer` | `31` |
| `enable_copysketch` | Save batch sketch files to output. | `boolean` | `true` |
| `enable_copysketch_singles` | Save individual single sketch files to output. | `boolean` | `true` |
| `enable_copymergedseqs` | Copy merged sequences to output. | `boolean` | `true` |
| `enable_copyintermediate` | Copy intermediate files to output. | `boolean` | `true` |

#### Read-based profiler choice and sylph <a name="read-based-profiler-choice-and-sylph"></a>

`--readbased_taxotools` chooses the profiler: `microcosm` (sourmash + YACHT, default), `sylph`, or `microcosm,sylph` (both). Several sourmash databases are given comma-separated (`--sourmash_database db1.zip,db2.zip`, with one taxonomy each in `--sourmash_taxonomy_csv`); YACHT takes one database and is skipped in that case.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `readbased_taxotools` | Read-based profiler(s): microcosm (sourmash + YACHT), sylph, or microcosm,sylph.<br>&bull; sylph profiles the paired reads directly (no read merging) and writes to Readbased_Analysis/sylph/. With both, each tool keeps its own output folder. --enable_singlesketch only changes the microcosm branch. | `string` | `microcosm` |
| `enable_singlesketch` | Enable per-sample processing mode using SOURMASH_SKETCH and SOURMASH_GATHER instead of batch processing with SOURMASH_MANYSKETCH and SOURMASH_FASTMULTIGATHER. Useful for HPC environments where per-sample job control is needed. | `boolean` | `false` |
| `skip_yacht` | Skip YACHT-based filtering and read-based results processing.<br>&bull; When enabled, the pipeline will skip YACHT analysis | `boolean` | `false` |
| **sylph** | | | |
| `sylph_database` | sylph database(s) (*.syldb/*.syl2db), comma-separated for several.<br>&bull; Required when --readbased_taxotools includes sylph. Example: --sylph_database "gtdb-r226-c200-dbv2.syl2db,fungi-refseq-2025-10-11-c200-dbv1.syldb". | `string` | `null` |
| `sylph_args` | Additional sylph profile arguments. | `string` | `null` |
| `enable_sylphtax` | Run sylph-tax taxprof on the sylph profiles (needs --sylph_taxonomy).<br>&bull; Writes per-sample *.sylphmpa, a merged clade x sample table, and with --readbased_postprocess phyloseq/all the phyloseq tables (tax_table.csv, otu_table.csv, sample_data.csv). | `boolean` | `false` |
| `sylph_taxonomy` | sylph-tax metadata file(s) matching the sylph database(s), comma-separated.<br>&bull; One metadata file per sylph database (the pipeline stops when the counts differ), all passed to one sylph-tax taxprof call (-t). Example for --sylph_database gtdb-r226-c200-dbv2.syl2db,fungi-refseq-2025-10-11-c200-dbv1.syldb: --sylph_taxonomy gtdb_r226_metadata.tsv.gz,fungi_refseq_2025-10-11_metadata.tsv.gz. | `string` | `null` |
| `sylph_datatype` | sylph value used for the merged sylph-tax table and the phyloseq otu_table.<br>&bull; sequence_abundance (default) runs sylph profile with --estimate-read-counts and uses the sylph-tax sequence_abundance column (share of reads). taxonomic_abundance uses sylph-tax relative_abundance (share of genomes). For the microcosm result see microcosm_datatype. | `string` | `sequence_abundance` |

#### Read-based post-processing <a name="read-based-post-processing"></a>

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `readbased_postprocess` | Optional post-processing mode for merged read-based Sourmash-YACHT results. Requires enable_readbase. The all mode creates default, phyloseq, and taxburst outputs and also collects RGI-BWT outputs when enable_rgi_bwt is enabled.<br>&bull; Valid values: all, phyloseq, taxburst, rgi_bwt. The rgi_bwt mode requires --enable_rgi_bwt. With all and RGI-BWT disabled, only the RGI-BWT output is skipped and the pipeline continues with a warning. | `string` | `null` |
| `readbased_postprocess_options` | Additional supported command-line options passed safely to bin/py_scripts/read_based/post_processing.py. Defaults to filtering YACHT results at min_coverage 0.05. | `string` | `--min_coverage 0.05` |
| `microcosm_datatype` | microcosm (sourmash + YACHT) value written to the phyloseq otu_table.csv.<br>&bull; sequence_abundance (default): n_unique_kmers, k-mer pseudo-counts of the read share, as before. taxonomic_abundance: f_taxonomic_at_rank, the share of genomes (sequence share / genome size match_genome_bp, renormalised per sample), like sylph's relative_abundance. The processed CSV always has both f_weighted_at_rank and f_taxonomic_at_rank.<br>&bull; taxonomic_abundance / f_taxonomic_at_rank is the share of classified genomes only. Unclassified reads have no genome size, so there is no unclassified row/value in this result (empty in the processed CSV, absent from the phyloseq otu_table.csv), and values sum to 100% of the classified part. Use sequence_abundance / f_weighted_at_rank to see the unclassified fraction. f_taxonomic_at_rank is a proportion, not a count: the taxonomic_abundance phyloseq table is not suitable for count-based differential abundance tools (DESeq2, ANCOM-BC2, ALDEx2); use sequence_abundance (k-mer pseudo-counts) for those. | `string` | `sequence_abundance` |

#### Read-based ARGs analysis <a name="read-based-args-analysis"></a>

Options for antimicrobial resistance gene identification using `rgi_bwt`.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `enable_rgi_bwt` | Enable `rgi_bwt` analysis for antimicrobial resistance genes. | `boolean` | `false` |
| `rgi_aligner` | &bull; RGI aligner (`kma`, `bowtie2`, `bwa`).<br>&bull; The default and recommended read aligner is [KMA](https://bitbucket.org/genomicepidemiology/kma/src/master) due to its documented [better performance for redundant databases](https://pubmed.ncbi.nlm.nih.gov/30157759/) such as CARD. | `string` | `kma` |
| `rgi_include_wildcard` | &bull; Include wildcard variants in RGI.<br>&bull; *Modifies tool parameter(s): `--include_wildcard`*.<br>&bull; If using a custom CARD database, the CARD-R database must also be downloaded to use this option. | `boolean` | `true` |
| `rgi_include_other_models` | &bull; Include other model types in RGI.<br>&bull; *Modifies tool parameter(s): `--include_other_models`*.<br>&bull; If using a custom CARD database, the CARD-R database must also be downloaded to use this option. | `boolean` | `false` |
| `rgi_bwt_args` | Additional RGI BWT arguments. | `string` | `--local --clean` |
| `rgi_preparecarddb_dir` | &bull; Directory for RGI database.<br>&bull; See [here](https://github.com/tnmquann/microcosm/wiki/Installation#4-card-database-for-rgi_bwt) for manual CARD database setup instructions. | `string` | `null` |
| `rgi_preparecarddb_args` | Additional RGI preparecarddb arguments. | `string` | `null` |
| `rgi_bwt_prefix` | Custom prefix for RGI bwt outputs. | `string` | `null` |
| `rgi_load_args` | Additional arguments appended to rgi load. | `string` | `null` |
| `save_rgi_db` | Save the downloaded CARD database prepared by RGI to <outdir>/Databases/RGI.<br>&bull; Used only when the pipeline downloads it (no local path given). Pass the saved folder on later runs to skip the download; set false to keep it only in the work directory. | `boolean` | `true` |

### Assembly-based sub-workflow <a name="assembly-based-sub-workflow"></a>

#### Assembly options <a name="assembly-options"></a>

Options controlling assembly workflows and read mapping.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_megahit` | Skip MEGAHIT assembly. | `boolean` | `false` |
| `skip_spades` | Skip metaSPAdes assembly. | `boolean` | `false` |
| `skip_quast` | Skip metaQUAST assembly quality assessment. | `boolean` | `false` |
| `megahit_options` | &bull; Additional command-line options to pass to MEGAHIT.<br>&bull; Example: adjusting presets (e.g. `--presets meta-large`), k-mers (e.g. `-k 21,33,55,77`) or adding other [advanced options](https://github.com/voutcn/megahit#advanced-usage).<br>&bull; Example usage: `--megahit_options “--presets meta-large”`. | `string` | `null` |
| `spades_options` | &bull; Additional command-line options to pass to SPAdes.<br>&bull; Example: adjusting k-mers (“-k 21,33,55,77”) or adding [advanced options](https://github.com/ablab/spades#advanced-options).<br>&bull; Example usage: `--spades_options “-k 21,33,55,77”`. | `string` | `null` |
| `megahit_fix_cpu_1` | &bull; Force MEGAHIT to use a single CPU.<br>&bull; MEGAHIT only generates reproducible results when run single-threaded.<br>&bull; Do not change the number of CPUs for the `megahit` process with a custom config file when using this parameter. | `boolean` | `false` |
| `spades_fix_cpus` | &bull; Set a fixed number of CPUs for SPAdes when >= 0.<br>&bull; SPAdes is designed to be deterministic for a given number of threads.<br>&bull; Do not change the number of CPUs for the `spades` process with a custom config file when using this parameter. | `integer` | `-1` |
| `save_spades_graph` | SPAdes: also publish the simplified assembly graph and the contig/scaffold paths. Since 2.0.2. | `boolean` | `true` |
| `skip_binning_bamabund` | Skip binning abundance (depth) preparation. Reads are still mapped once when contig analysis runs. | `boolean` | `false` |
| `binprepare_mappertool` | Read mapper (`bowtie2`, `bwamem2`), used **once** per assembly for both contig analysis (coverage) and binning (depths). | `string` | `bowtie2` |
| `bowtie2_mode` | Bowtie2 alignment mode (e.g., '--very-sensitive'). | `string` | `null` |
| `save_assembly_mapped_reads` | Save the sorted BAM and BAI files of the read mapping (`Binning/mapping/sorted_bam/`), shared by contig analysis and binning. | `boolean` | `true` |

#### Contig analysis options <a name="contig-analysis-options"></a>

Options for analyzing assembled contigs, including annotation and classification.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_contig_analysis` | Skip the entire contig analysis subworkflow. | `boolean` | `false` |
| **Annotation** | | | |
| `skip_contig_annotation` | Skip contig annotation. | `boolean` | `false` |
| `annotation_tool` | Tool for contig annotation (`pyrodigal`, `prokka`). | `string` | `pyrodigal` |
| `save_contig_annotations` | Save gene annotations in results directory. | `boolean` | `true` |
| **Pyrodigal** | | | |
| `annotation_pyrodigal_singlemode` | &bull; Use single-genome mode for long sequences.<br>&bull; *Modifies tool parameter(s): `-p`*. | `boolean` | `false` |
| `annotation_pyrodigal_closed` | &bull; Disallow partial genes on contig edges, resulting in closed ends.<br>&bull; Should only be activated for genomes where it is sure the first and last bases of the sequence(s) do not fall inside a gene.<br>&bull; Run together with `-p single`.<br>&bull; *Modifies tool parameter(s): `-c`*. | `boolean` | `false` |
| `annotation_pyrodigal_transtable` | Translation table.<br>&bull; All possible genetic code translation tables can be found [here](https://en.wikipedia.org/wiki/List_of_genetic_codes).<br>&bull; The default is set at 11, which is used for standard Bacteria/Archeal.<br>&bull; *Modifies tool parameter(s): `-g`*. | `integer` | `11` |
| `annotation_pyrodigal_forcenonsd` | Forces Pyrodigal to a full scan for motifs rather than activating the Shine-Dalgarno RBS finder.<br>&bull; *Modifies tool parameter(s): `-n`*. | `boolean` | `false` |
| `annotation_pyrodigal_usespecialstopcharacter` | Append asterisks (*) as stop codon.<br>&bull; *Modifies tool parameter(s): `--no-stop-codon`*. | `boolean` | `false` |
| **Prokka (General)** | | | |
| `annotation_prokka_singlemode` | Use genome-length optimised mode.<br>&bull; By default, Prokka’s `--metagenome` mode is used in the pipeline to improve the gene prediction of highly fragmented metagenomes.<br>&bull; By specifying this parameter Prokka will instead use its default mode that is optimised for singular ‘complete’ genome sequences. | `boolean` | `false` |
| `annotation_prokka_rawproduct` | Suppress default clean-up of annotations to standardise them to Genbank/ENA conventions.<br>&bull; ‘Vague names’ are set to ‘hypothetical proteins’, ‘possible/probable/predicted’ are set to ‘putative’ and ‘EC/CPG and locus tag ids’ are removed.<br>&bull; *Modifies tool parameter(s): `--rawproduct`*. | `boolean` | `false` |
| `annotation_prokka_kingdom` | Prokka kingdom (Bacteria: default, Archaea, Mitochondria, Viruses).<br>&bull; *Modifies tool parameter(s): `--kingdom`*. | `string` | `Bacteria` |
| `annotation_prokka_gcode` | Prokka genetic code.<br>&bull; All possible genetic codes (1-25) used for gene annotation can be found [here](https://en.wikipedia.org/wiki/List_of_genetic_codes).<br>&bull; This flag is required if the flag `--kingdom` is assigned.<br>&bull; *Modifies tool parameter(s): `--gcode`*. | `integer` | `11` |
| `annotation_prokka_cdsrnaolap` | Allow tRNA to overlap CDS.<br>&bull; *Modifies tool parameter(s): `--cdsrnaolap`*. | `boolean` | `false` |
| `annotation_prokka_rnammer` | Use RNAmmer for rRNA prediction.<br>&bull; Activates [RNAmmer](https://services.healthtech.dtu.dk/service.php?RNAmmer-1.2) instead of the Prokka default [Barrnap](https://github.com/tseemann/barrnap) for rRNA prediction.<br>&bull; *Modifies tool parameter(s): `--rnammer`*. | `boolean` | `false` |
| `annotation_prokka_mincontiglen` | Minimum contig size for annotation (bp).<br>&bull; The Prokka developers recommend that this should be ≥ 200 bp, if you plan to submit such annotations to NCBI.<br>&bull; *Modifies tool parameter(s): `--mincontiglen`*. | `integer` | `1` |
| `annotation_prokka_evalue` | E-value cut-off for Prokka similarity searches.<br>&bull; *Modifies tool parameter(s): `--evalue`*. | `number` | `0.000001` |
| `annotation_prokka_coverage` | Minimum coverage percentage for Prokka annotation.<br>&bull; This must be set between 0-100.<br>&bull; *Modifies tool parameter(s): `--coverage`*. | `integer` | `80` |
| `annotation_prokka_compliant` | Force Genbank/ENA/DDJB compliance.<br>&bull; This is activated in combination with `--centre [X]` when contig headers supplied by the user are non-conforming.<br>&bull; This flag activates `--genes --mincontiglen 200`.<br>&bull; *Modifies tool parameter(s): `--compliant`*. | `boolean` | `true` |
| `annotation_prokka_addgenes` | Add gene features for each CDS hit.<br>&bull; *Modifies tool parameter(s): `--addgene`*. | `boolean` | `false` |
| `annotation_prokka_retaincontigheaders` | Retain contig names.<br>&bull; This parameter allows prokka to retain the original contig names by activating `PROKKA`’s `--force` flag.<br>&bull; If set to `false`, it activates `PROKKA`’s flags `--locus-tag PROKKA --centre CENTER`. | `boolean` | `false` |
| **geNomad** | | | |
| `genomad_db` | Path to local geNomad database.<br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `save_genomad_db` | Save downloaded geNomad database. | `boolean` | `true` |
| `skip_genomad_e2e` | Skip geNomad virus/plasmid identification. | `boolean` | `false` |
| `genomad_min_score` | Minimum score to flag a sequence as virus or plasmid in [post-classification filtering](https://portal.nersc.gov/genomad/post_classification_filtering.html).<br>&bull; *Modifies tool parameter(s): `--min-score`*. | `number` | `0.7` |
| `genomad_splits` | Splits the marker database into smaller chuncks and searches each of them independently to prevent running out of memory.<br>&bull; *Modifies tool parameter(s): `--splits`*. | `integer` | `1` |
| `genomad_e2e_options` | Additional command-line options for geNomad.<br>&bull; Defaults to enabling [genomad’s score calibration algorithm](https://portal.nersc.gov/genomad/score_calibration.html), which uses sample composition data to estimate the true underlying probabilities. | `string` | `--enable-score-calibration` |
| **skani** | | | |
| `skani_db` | Path to skani database.<br>&bull; Defaults to **no** automatic download if this parameter is not provided.<br>&bull; See available databases [here](https://github.com/tnmquann/microcosm/wiki/Installation#6-skani). | `string` | `null` |
| `skip_skani_search` | Skip skani ANI-based classification. | `boolean` | `true` |
| `skani_search_options` | Additional skani arguments. | `string` | `null` |
| **Tiara** | | | |
| `skip_tiara_contigqc` | Skip Tiara domain classification for contigs. | `boolean` | `false` |
| `tiara_min_length` | Minimum contig length for Tiara to use for domain classification.<br>&bull; For accurate classification, should be longer than 3000 bp. | `integer` | `3000` |

#### Binning options <a name="binning-options"></a>

Options for metagenomic binning, refinement, and post-processing.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_binning` | Skip the entire binning workflow. | `boolean` | `false` |
| `min_contig_size` | Minimum contig size for binning (bp).<br>&bull; For forwarding into downstream analysis, i.e. QUAST and BUSCO. | `integer` | `1500` |
| `min_length_unbinned_contigs` | Minimal length of contigs that are not part of any bin but treated as individual genome.<br>&bull; Contigs that do not fulfill the thresholds of `--min_length_unbinned_contigs` and `--max_unbinned_contigs` are pooled for downstream analysis and reporting.<br>&bull; Contigs that also do not fullfill `--min_contig_size` are not considered further. | `integer` | `1000000` |
| `max_unbinned_contigs` | Maximal number of contigs that are not part of any bin but treated as individual genome.<br>&bull; Contigs that do not fulfill the thresholds of `--min_length_unbinned_contigs` and `--max_unbinned_contigs` are pooled for downstream analysis and reporting.<br>&bull; Contigs that also do not fullfill `--min_contig_size` are not considered further. | `integer` | `100` |
| **Binning tools** | | | |
| `skip_concoct` | Skip CONCOCT binning.<br>&bull; This option should be enabled for complex or shallow metagenomes to reduce runtime. | `boolean` | `true` |
| `skip_vamb` | Skip VAMB binning.<br>&bull; This option should be enabled for complex or shallow metagenomes to reduce runtime. | `boolean` | `true` |
| `skip_metabat2` | Skip MetaBAT2 binning. | `boolean` | `false` |
| `skip_maxbin2` | Skip MaxBin2 binning. | `boolean` | `false` |
| `skip_comebin` | Skip COMEBin binning. | `boolean` | `false` |
| `skip_semibin` | Skip SemiBin2 binning. | `boolean` | `false` |
| `comebin_seed_fallback` | COMEBin: seed with the two longest contigs when the marker gene seed step finds no seeds (sample dominated by one genome). Since 2.0.2. | `boolean` | `true` |
| `comebin_save_embeddings` | COMEBin: publish the contig embeddings (`embeddings.npy`, `covembeddings.npy`, `embedding_ids.txt`). Since 2.0.2. | `boolean` | `false` |
| `vamb_minfasta` | VAMB: minimum bin size (bp) written as a FASTA bin (`--minfasta`). Since 2.0.2. | `integer` | `200000` |
| `concoct_chunksize` | CONCOCT: length of the pieces contigs are cut into before binning (`cut_up_fasta.py -c`). Since 2.0.2. | `integer` | `10000` |
| `concoct_overlap` | CONCOCT: overlap between consecutive pieces (`cut_up_fasta.py -o`); must be smaller than `concoct_chunksize`. Since 2.0.2. | `integer` | `0` |
| `concoct_merge_last` | CONCOCT: merge the last, shorter piece of each contig into the previous one (`cut_up_fasta.py --merge_last`). Since 2.0.2. | `boolean` | `true` |
| `metabat_rng_seed` | Random seed for MetaBAT2.<br>&bull; MetaBAT2 is run by default with a fixed seed within this pipeline, thus producing reproducible results.<br>&bull; Set the parameter to 0 to use a random seed. | `integer` | `1` |
| `semibin_environment` | Pre-trained model for SemiBin2 for single sample assemblies.<br>&bull; See the list of pre-trained models [here](https://github.com/BigDataBiology/SemiBin/tree/v2.2.1#:~:text=The%20following%20environments%20are%20supported%3A). | `string` | `human_gut` |
| **Refinement/Ensemble binners** | | | |
| `skip_binning_refinement` | Skip binning refinement workflow. | `boolean` | `false` |
| `refine_tool` | Tool for bin refinement (`dastool`, `binette`). | `string` | `binette` |
| `refine_bins_dastool_threshold` | Score threshold for single-copy gene selection algorithm to keep selecting bins, with a value ranging from 0-1.<br>&bull; *Modifies tool parameter(s): `--score_threshold`*. | `number` | `0.5` |
| `refine_bins_binette_contamination_weight` | Binette contamination weight.<br>&bull; Bin are scored as follow: `Completeness - weight * Contamination`.<br>&bull; A low contamination_weight favor complete bins over low contaminated bins.<br>&bull; *Modifies tool parameter(s): `--contamination_weight`*. | `number` | `5` |
| `refine_bins_binette_min_completeness` | Binette minimum completeness threshold for final bin selections.<br>&bull; *Modifies tool parameter(s): `--min_completeness`*. | `number` | `40` |
| **Post-binning** | | | |
| `postbinning_input` | Specify which binning output is sent for downstream annotation, taxonomic classification, bin quality control etc. (`raw_bins_only`, `refined_bins_only`, `both`).<br>&bull; `raw_bins_only`: only bins (and unbinned contigs) from the binners.<br>&bull; `refined_bins_only`: only bins (and unbinned contigs) from the bin refinement step.<br>&bull; `both`: bins and unbinned contigs from both the binning and bin refinement steps. | `string` | `both` |
| `exclude_unbins_from_postbinning` | Exclude unbinned contigs from downstream analysis.<br>&bull; If you’re not interested in assemby results that are not considered ‘genome level’, excluding unbinned contigs can greatly speed up downstream steps such as Prokka. | `boolean` | `false` |
| `bin_domain_classification` | Enable bin domain classification workflow. | `boolean` | `false` |
| `bin_domain_classification_tool` | Tool for domain classification (`tiara`). | `string` | `tiara` |

#### Bin quality control options <a name="bin-quality-control-options"></a>

Options for assessing bin quality.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_binqc` | Skip bin quality control. | `boolean` | `false` |
| `binqc_tool` | Tool for bin quality assessment (`busco`, `checkm`, `checkm2`). | `string` | `checkm2` |
| `assembly_stats_params` | Additional parameters for assembly statistics script (located in `./bin/py_scripts/assembly_based/assembly_stats.py`). | `string` | `null` |
| **BUSCO** | | | |
| `busco_db` | Path to BUSCO database.<br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `busco_db_lineage` | BUSCO lineage dataset.<br>&bull; Name of the BUSCO `*_odb10` or `*_odb12` lineage to check against.<br>&bull; Additionally supports ‘auto’, ‘auto_prok’ and ‘auto_euk’ for automatic lineage selection mode. | `string` | `auto` |
| `save_busco_db` | Save downloaded BUSCO database. | `boolean` | `false` |
| `busco_clean` | Clean up BUSCO temporary files. | `boolean` | `true` |
| **CheckM** | | | |
| `checkm_db` | Path to CheckM database.<br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `checkm_download_url` | URL for CheckM database download. | `string` | `https://zenodo.org/records/7401545/files/checkm_data_2015_01_16.tar.gz` |
| `save_checkm_data` | Save downloaded CheckM database. | `boolean` | `false` |
| **CheckM2** | | | |
| `checkm2_db` | Path to CheckM2 database.<br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `checkm2_db_version` | Zenodo record ID for CheckM2 database. | `integer` | `14897628` |
| `save_checkm2_data` | Save downloaded CheckM2 database. | `boolean` | `false` |
| **GUNC** | | | |
| `run_gunc` | Run GUNC chimera detection. | `boolean` | `false` |
| `gunc_database_type` | GUNC database to download when `--gunc_db` is not set (`progenomes_2.1`, `progenomes_3`, `gtdb_95`, `gtdb_214`).<br>&bull; The pre-2.0.2 values `progenomes` and `gtdb` become `progenomes_2.1` and `gtdb_95`, with a warning. | `string` | `progenomes_2.1` |
| `gunc_db` | Path to GUNC database.<br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `gunc_save_db` | Save downloaded GUNC database. | `boolean` | `false` |

#### Bin annotation options <a name="bin-annotation-options"></a>

Options for annotating bins.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_bin_annotation` | Skip bin annotation workflow. | `boolean` | `false` |
| `bin_annotation_tool` | Tool for bin annotation (`prokka`, `bakta`). | `string` | `prokka` |
| `save_bin_annotations` | Save annotation results. | `boolean` | `true` |
| **Prokka (Bins)** | | | |
| `prokka_bins_fast_mode` | Specify to skip CDS/product searching in Prokka runs. | `boolean` | `false` |
| `prokka_bins_with_compliance` | &bull; Enable compliance mode for NCBI/ENA submission.<br>&bull; Sometimes Prokka will complain that your contig names are too long and fail. This particularly happens with metaSPAdes assemblies. | `boolean` | `false` |
| `prokka_bins_compliance_centre` | Sequencing centre ID for compliance mode for making NCBI Genbank/ENA compatible annotation files (required when specifying `--prokka_with_compliance`). | `string` | `null` |
| **Bakta** | | | |
| `annotation_bakta_db` | Path to Bakta database. | `string` | `null` |
| `annotation_bakta_db_downloadtype` | Bakta database type (`full`, `light`). | `string` | `full` |
| `save_bakta_db` | Save downloaded Bakta database. | `boolean` | `true` |
| `annotation_bakta_singlemode` | Use the default genome-length optimised mode (rather than the metagenome mode).<br>&bull; By default, Bakta’s `--meta` mode is used in the pipeline to improve the gene prediction of highly fragmented metagenomes. | `boolean` | `false` |
| `annotation_bakta_mincontiglen` | Minimum contig length for Bakta (bp).<br>&bull; If run with `--annotation_bakta_compliant`, the minimum contig length must be set to 200.<br>&bull; *Modifies tool parameter(s): `--min-contig-length`*. | `integer` | `1` |
| `annotation_bakta_translationtable` | Translation table for Bakta annotation.<br>&bull; All possible genetic codes (1-25) used for gene annotation can be found [here](https://en.wikipedia.org/wiki/List_of_genetic_codes).<br>&bull; *Modifies tool parameter(s): `--translation-table`*. | `integer` | `11` |
| `annotation_bakta_gram` | Gram staining for Bakta annotation (`+`, `-`, `?`).<br>&bull; *Modifies tool parameter(s): `--gram`*. | `string` | `?` |
| `annotation_bakta_complete` | All sequences are complete replicons.<br>&bull; *Modifies tool parameter(s): `--complete`*. | `boolean` | `false` |
| `annotation_bakta_renamecontigheaders` | Rename contig headers.<br>&bull; *Modifies tool parameter(s): `--keep-contig-headers`*. | `boolean` | `false` |
| `annotation_bakta_compliant` | Force GenBank/ENA/DDBJ compliance.<br>&bull; CDS without any attributed hits and those without gene symbols or product descriptions different from hypothetical will be marked as ‘hypothetical’.<br>&bull; When activated the `--min-contig-length` will be set to 200.<br>&bull; *Modifies tool parameter(s): `--compliant`*. | `boolean` | `false` |
| `annotation_bakta_trna` | Activate tRNA detection & annotation. | `boolean` | `false` |
| `annotation_bakta_tmrna` | Activate tmRNA detection & annotation. | `boolean` | `false` |
| `annotation_bakta_rrna` | Activate rRNA detection & annotation. | `boolean` | `false` |
| `annotation_bakta_ncrna` | Activate ncRNA detection & annotation. | `boolean` | `false` |
| `annotation_bakta_ncrnaregion` | Activate ncRNA region detection & annotation. | `boolean` | `false` |
| `annotation_bakta_crispr` | Activate CRISPR array detection & annotation. | `boolean` | `false` |
| `annotation_bakta_skipcds` | Activate CDS detection & annotation. | `boolean` | `false` |
| `annotation_bakta_pseudo` | Activate pseudogene detection & annotation. | `boolean` | `false` |
| `annotation_bakta_skipsorf` | Activate sORF detection & annotation. | `boolean` | `false` |
| `annotation_bakta_gap` | Activate gap detection & annotation. | `boolean` | `false` |
| `annotation_bakta_ori` | Activate oriC/oriT detection & annotation. | `boolean` | `false` |
| `annotation_bakta_activate_plot` | Activate circular genome plotting. | `boolean` | `false` |
| `annotation_bakta_hmms` | Custom HMM models.<br>&bull; Bakta accepts user-provided trusted HMMs via `--hmms` in HMMER’s text format.<br>&bull; If set, Bakta will adhere to the *trusted cutoff* specified in the HMM header.<br>&bull; In addition, a max. evalue threshold of 1e-6 is applied. | `string` | `null` |

#### Bin classification options <a name="bin-classification-options"></a>

Options for taxonomic classification of bins.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_bin_classification` | Skip bin taxonomic classification. | `boolean` | `false` |
| `bin_classifier` | Bin classifier: sourmash (default) or gtdbtk. | `string` | `sourmash` |
| **GTDB-Tk** (`--bin_classifier gtdbtk`) | | | |
| `gtdbtk_db` | GTDB-Tk reference data directory (needed with --bin_classifier gtdbtk).<br>&bull; Unpacked GTDB-Tk reference data for GTDB-Tk 2.5.2 (GTDB release226; read only), e.g. --gtdbtk_db /path/to/gtdb/release226 (the folder that contains metadata/, markers/, skani/ ...). | `string` | `null` |
| `gtdbtk_args` | Extra GTDB-Tk classify_wf options.<br>&bull; Added after --extension and --pplacer_cpus, e.g. '--min_perc_aa 10 --min_af 0.65' (GTDB-Tk defaults) or '--skip_ani_screen'. | `string` | `null` |
| `gtdbtk_pplacer_cpus` | CPUs for pplacer inside GTDB-Tk (its memory grows with each CPU). | `integer` | `1` |
| `gtdbtk_pplacer_scratch` | Let pplacer use a scratch folder (lower memory, more disk I/O). | `boolean` | `true` |

This step uses sourmash-related parameters from read-based taxonomic profiling.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `sourmash_database` | Path to sourmash database (.rocksdb, .zip, or directory).<br>&bull; The pipeline supports using multiple databases separated by commas (Example: `--sourmash_database "/path/to/db1.zip,/path/to/db2.zip"`).<br>&bull; See [here](https://github.com/tnmquann/microcosm/wiki/Installation#2-sourmash) for instructions on preparing the database. | `string` | `null` |
| `sourmash_taxonomy_csv` | Path to taxonomy lineages CSV file for sourmash.<br>&bull; You can download these files (identified by the `.lineages.csv` extension) from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/).<br>&bull; The pipeline supports using multiple taxonomy lineages CSV files separated by commas, one per database (Example: `--sourmash_taxonomy_csv "/path/to/tax1.csv,/path/to/tax2.csv"`). | `string` | `null` |
| `sourmash_ksize` | k-mer size for sourmash sketching. | `integer` | `31` |
| `sourmash_thresholdbp` | Threshold in base pairs for sourmash gather.<br>&bull; See [here](https://github.com/sourmash-bio/sourmash/issues/995) for usage details. | `integer` | `50000` |
| `sourmash_output_format` | sourmash output format.<br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/command-line.html#id17) for usage details.<br>&bull; Currently, the pipeline best supports the `csv_summary` format. | `string` | `csv_summary` |
| `sourmash_profile` | sourmash sketch profile.<br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/sourmash-sketch.html#id13) for usage details. | `string` | `dna,k=31,k=51,scaled=1000,abund` |

### Bacterial genome analysis <a name="bacterial-genome-analysis"></a>

Typing and AMR profiling of bacterial genomes: the `d__Bacteria` bins of an assembly run (`--enable_bacterial_downstream`) or standalone genome FASTAs (`--genome_input`). Every database parameter is optional: a missing database is downloaded and, by default, saved to `${outdir}/Databases/<Tool>/`. See the [cookbook](https://github.com/tnmquann/microcosm/wiki/microcosm-cookbook#bacterial-genome-analysis) for examples.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| **Routing** | | | |
| `enable_bacterial_downstream` | Route assembly-produced bins with resolved d__Bacteria lineage into bacterial downstream analysis.<br>&bull; This switch is for the ordinary assembly/binning route. Supplying --genome_input activates the same downstream routing contract automatically. | `boolean` | `false` |
| `bacterial_decision_table` | TSV of per-lineage y/n decisions for the bacterial downstream steps.<br>&bull; Columns: `lineage_pattern` (a whole GTDB taxon at any rank), optional `label`, one `y`/`n` column per step, and optional per-lineage parameter columns (`<tool>_args`, `amrfinderplus_organism`, `resfinder_species`). The most specific matching row wins.<br>&bull; See the [cookbook](https://github.com/tnmquann/microcosm/wiki/microcosm-cookbook#per-lineage-decision-table) and `assets/bacterial_decision_table_example.tsv`. | `string` | `null` |
| `kleborate_preset_map` | TSV mapping GTDB lineage to a Kleborate v3 preset and module list.<br>&bull; Columns lineage_pattern, preset (may be empty), modules. The first row whose lineage_pattern occurs in the genome lineage wins; genomes with no match skip Kleborate. GTDB suffixes such as _B are ignored when matching (s__Enterococcus_B faecium matches s__Enterococcus faecium). Default: assets/kleborate_presets.tsv (the 3_kleb.sh rules). | `string` | `null` |
| `amrfinderplus_organism_map` | TSV mapping GTDB lineage to AMRFinderPlus --organism.<br>&bull; Columns lineage_pattern, organism. The first row whose lineage_pattern occurs in the genome lineage wins; no match = no --organism. GTDB suffixes such as _B are ignored when matching (s__Enterococcus_B faecium matches s__Enterococcus faecium). Default: assets/amrfinderplus_organisms.tsv (the 5_amr.sh list). | `string` | `null` |
| **Turn tools off** | | | |
| `skip_mlst` | Skip MLST in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_virulencefinder` | Skip VirulenceFinder in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_plasmidfinder` | Skip PlasmidFinder in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_kleborate` | Skip Kleborate in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_sistr` | Skip SISTR (also stops GenoTyphi and Paratype, which are routed by the SISTR serovar) in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_seqsero2` | Skip SeqSero2 in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_genotyphi` | Skip Mykrobe + GenoTyphi for SISTR Typhi genomes in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_paratype` | Skip Paratype for SISTR Paratyphi A genomes in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_amrfinderplus` | Skip AMRFinderPlus in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_abricate` | Skip ABRicate in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_rgi` | Skip RGI in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_resfinder` | Skip ResFinder/PointFinder/DisinFinder in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_deeparg` | Skip DeepARG in the bacterial downstream analysis. | `boolean` | `false` |
| `skip_argnorm` | Skip ARGnorm in the bacterial downstream analysis. | `boolean` | `false` |
| **General typing** | | | |
| `mlst_args` | Additional arguments appended to MLST (e.g. --scheme klebsiella). | `string` | `null` |
| `virulencefinder_db` | VirulenceFinder database directory (must contain config and notes.txt).<br>&bull; Optional. When unset, virulencefinder_db is downloaded at a fixed revision into the run work directory. | `string` | `null` |
| `virulencefinder_db_revision` | virulencefinder_db commit/tag downloaded when --virulencefinder_db is not set (065b8d1 = virulencefinder-3.2.1). | `string` | `065b8d1` |
| `save_virulencefinder_db` | Save the downloaded VirulenceFinder database to <outdir>/Databases/VirulenceFinder.<br>&bull; Used only when the pipeline downloads it (no local path given). Pass the saved folder on later runs to skip the download; set false to keep it only in the work directory. | `boolean` | `true` |
| `virulencefinder_args` | Additional arguments appended to VirulenceFinder. | `string` | `null` |
| `virulencefinder_min_coverage` | Minimum breadth-of-coverage threshold for VirulenceFinder. | `number` | `0.6` |
| `virulencefinder_min_identity` | Minimum identity threshold for VirulenceFinder. | `number` | `0.9` |
| `plasmidfinder_args` | Additional arguments appended to PlasmidFinder. | `string` | `null` |
| **AMR: AMRFinderPlus** | | | |
| `amrfinderplus_db` | AMRFinderPlus 4.x database directory (a dated version folder or its latest link).<br>&bull; Optional. When unset, amrfinder_update downloads the current database into the run work directory. A database made for AMRFinderPlus 3.x is not compatible. | `string` | `null` |
| `save_amrfinderplus_db` | Save the downloaded AMRFinderPlus database to <outdir>/Databases/AMRFinderPlus.<br>&bull; Used only when the pipeline downloads it (no local path given). Pass the saved folder on later runs to skip the download; set false to keep it only in the work directory. | `boolean` | `true` |
| `amrfinderplus_args` | AMRFinderPlus run arguments.<br>&bull; Default --plus as in 5_amr.sh. Replaces the default when set, so keep --plus if you want it. --organism is added per genome from --amrfinderplus_organism_map. | `string` | `--plus` |
| **AMR: ABRicate** | | | |
| `abricate_db` | Optional read-only custom ABRicate data directory.<br>&bull; Leave unset to use the database bundled with the installed ABRicate container. When set, the directory must contain --abricate_db_id. | `string` | `null` |
| `abricate_db_id` | ABRicate database identifier passed with --db. | `string` | `ncbi` |
| `abricate_db_version` | Explicit ABRicate database version label recorded by hAMRonization. | `string` | `2021-Mar-27` |
| `abricate_args` | Additional arguments appended to ABRicate after the configured --db value. | `string` | `null` |
| **AMR: RGI main (CARD database shared with rgi_bwt)** | | | |
| `rgi_main_args` | rgi main arguments.<br>&bull; Default as in 5_amr.sh. --input_type contig and --local are always added. | `string` | `--clean -g PYRODIGAL` |
| **AMR: ResFinder / PointFinder / DisinFinder** | | | |
| `resfinder_db` | resfinder_db directory for ResFinder 4.7.2.<br>&bull; Optional. When resfinder_db, pointfinder_db or disinfinder_db is unset, the missing ones are downloaded at tag resfinder-4.7.2 into the run work directory. | `string` | `null` |
| `pointfinder_db` | pointfinder_db directory for ResFinder 4.7.2.<br>&bull; Optional; downloaded when unset. PointFinder runs when the genome species (else genus) has a folder in this database, as in 5_amr.sh. | `string` | `null` |
| `disinfinder_db` | disinfinder_db directory for ResFinder 4.7.2.<br>&bull; Optional; downloaded at tag resfinder-4.7.2 when unset. | `string` | `null` |
| `resfinder_db_revision` | CGE git tag/commit downloaded for resfinder_db, pointfinder_db and disinfinder_db when they are not supplied. | `string` | `resfinder-4.7.2` |
| `save_resfinder_db` | Save the downloaded ResFinder, PointFinder and DisinFinder databases to <outdir>/Databases/ResFinder.<br>&bull; Used only when the pipeline downloads it (no local path given). Pass the saved folder on later runs to skip the download; set false to keep it only in the work directory. | `boolean` | `true` |
| `resfinder_args` | ResFinder arguments.<br>&bull; Default as in 5_amr.sh. --point --species is added when the genome species or genus has a PointFinder folder. | `string` | `--acquired --disinfectant` |
| **AMR: DeepARG** | | | |
| `deeparg_db` | DeepARG data folder (contains database/ and model/).<br>&bull; Optional. When unset, deeparg download_data fetches it into the run work directory (about 1 GB, slow). | `string` | `null` |
| `deeparg_db_version` | DeepARG database version recorded by hAMRonization. | `string` | `2` |
| `save_deeparg_db` | Save the downloaded DeepARG data folder to <outdir>/Databases/DeepARG.<br>&bull; Used only when the pipeline downloads it (no local path given). Pass the saved folder on later runs to skip the download; set false to keep it only in the work directory. | `boolean` | `true` |
| `deeparg_model` | DeepARG model: SS (short sequences, 5_amr.sh) or LS (long sequences, e.g. predicted genes). | `string` | `SS` |
| `deeparg_args` | Additional arguments appended to DeepARG predict. | `string` | `null` |
| **Klebsiella** | | | |
| `kleborate_args` | Additional arguments appended to Kleborate. | `string` | `null` |
| **Salmonella** | | | |
| `sistr_args` | Additional arguments appended to SISTR. | `string` | `null` |
| `seqsero2_args` | SeqSero2 arguments.<br>&bull; Default as in 4_sal.sh (k-mer mode, assembly input). | `string` | `-m k -t 4` |
| `mykrobe_args` | Additional arguments appended to Mykrobe predict. | `string` | `null` |
| `paratype_bundle` | Optional local Paratype checkout (github.com/CHRF-Genomics/Paratype).<br>&bull; Used only for genomes whose SISTR serovar is Paratyphi A. If not set, Paratype is cloned at a fixed commit when such a genome is found. The directory must contain paratype.py, SParatyphiAKU12601.fasta, SParatyphiA_genotype_specific_alleles.txt and SParatyphiA_gene_mutation_codons.txt; it is copied into each task and never modified. | `string` | `null` |
| `paratype_revision` | Paratype (github.com/CHRF-Genomics/Paratype) commit cloned when --paratype_bundle is not set. | `string` | `099db9b4de828e9c993fe76164f85731f6368e86` |
| `save_paratype_db` | Save the downloaded Paratype checkout to <outdir>/Databases/ParaType.<br>&bull; Used only when the pipeline downloads it (no local path given). Pass the saved folder on later runs to skip the download; set false to keep it only in the work directory. | `boolean` | `true` |
| `paratype_args` | Additional arguments appended to Paratype. | `string` | `null` |

### MultiQC report <a name="multiqc-report"></a>

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_multiqc` | Skip the final MultiQC report (${outdir}/MultiQC).<br>&bull; Sections: microcosm top taxa (tab per rank; needs --readbased_postprocess all; follows --microcosm_datatype), sylph profile and sylph-tax top taxa (tab per rank; --enable_sylphtax; follow --sylph_datatype), bacterial genome overview, FastQC/fastp, bin QC (CheckM2, CheckM, BUSCO, QUAST), Prokka, run summary and software versions. Styled by assets/multiqc_config.yml and assets/microcosm_logo.png. | `boolean` | `false` |
| `multiqc_config` | Custom MultiQC config file. | `string` | `null` |
| `multiqc_extra_config` | Additional MultiQC config file. | `string` | `null` |
| `multiqc_logo` | Logo for the MultiQC report. | `string` | `null` |
| `multiqc_replace_names` | TSV for MultiQC --replace-names. | `string` | `null` |
| `multiqc_sample_names` | TSV for MultiQC --sample-names. | `string` | `null` |

### Other options <a name="other-options"></a>

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_preprocess` | Skip the entire preprocessing workflow (QC and host removal).<br>&bull; When enabled, the pipeline will use input reads directly for downstream analysis, bypassing Fastp and Hostile steps | `boolean` | `false` |
| `cleanup` | Clean up intermediate files after completion. | `boolean` | `false` |
| `cleanup_patterns` | List of file/directory patterns to clean up when cleanup is enabled. | `array` | `work, intermediate_files, .nextflow*, .command.*, process_tmp` |
| `email` | Email address for completion notification. | `string` | `null` |
| `config_profile_name` | Institutional config name. | `string` | `null` |
| `config_profile_description` | Institutional config description. | `string` | `null` |
| `trace_report_suffix` | Suffix to add to the trace report filename. Default is the date and time in the format yyyy-MM-dd_HH-mm-ss. | `string` | `null` |
| `help` | Show the concise pipeline help message and exit. | `boolean` | `false` |
| `help_full` | Show the full pipeline help message, including hidden parameters, and exit. | `boolean` | `false` |
| `show_hidden` | Include hidden parameters when rendering the help message. | `boolean` | `false` |
