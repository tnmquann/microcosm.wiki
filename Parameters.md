### Table of Contents
- [Table of Contents](#table-of-contents)
- [Input/Output options ](#inputoutput-options-)
- [Resource options ](#resource-options-)
- [Preprocess subworkflow ](#preprocess-subworkflow-)
- [Read-based subworkflow ](#read-based-subworkflow-)
  - [Read-based taxonomic profiling ](#read-based-taxonomic-profiling-)
  - [Read-based ARGs analysis ](#read-based-args-analysis-)
- [Assembly-based sub-workflow ](#assembly-based-sub-workflow-)
  - [Assembly options ](#assembly-options-)
  - [Contig analysis options ](#contig-analysis-options-)
  - [Binning options ](#binning-options-)
  - [Bin quality control options ](#bin-quality-control-options-)
  - [Bin annotation options ](#bin-annotation-options-)
  - [Bin classification options ](#bin-classification-options-)

---

### Input/Output options <a name="input-output-options"></a>

Define where the pipeline should find input data and save output data.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `input` | &bull; Path to input CSV file containing sample information or directory containing FASTQ files.<br><br>&bull; See [input specifications](https://github.com/tnmquann/profiler_sourmash/wiki/Usage#input-specifications-) for details. | `string` | `null` |
| `outdir` | The output directory where results will be saved. | `string` | `./results` |
| `input_format` | Format of input files. Can be either `csv` or `directory`. | `string` | `csv` |
| `publish_dir_mode` | &bull; Method used to save pipeline results to output directory.<br><br>&bull; Available options: `symlink`, `rellink`, `link`, `copy`, `copyNoFollow`, `move`. | `string` | `copy` |

### Resource options <a name="resource-options"></a>

Global and profile-specific resource allocation limits. We recommend adjusting these only when necessary. These parameters can be batch adjusted in the `REPORTING & UTILITIES` section of `./conf/base.config`.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `max_cpus` | Maximum number of CPUs that can be requested for any process. | `integer` | `20` |
| `max_memory` | Maximum memory allocation that can be requested for any process. | `string` | `60.GB` |
| `max_time` | Maximum time limit that can be requested for any process. | `string` | `24.h` |
| `default_max_cpu` | Default CPU allocation for standard processes. | `integer` | `1` |
| `default_max_mem` | Default memory allocation for standard processes. | `string` | `7.GB` |
| `default_max_time` | Default time limit for standard processes. | `string` | `4.h` |
| `single_max_cpu` | CPU allocation for single-threaded processes. | `integer` | `1` |
| `single_max_mem` | Memory allocation for single-threaded processes. | `string` | `6.GB` |
| `single_max_time` | Time limit for single-threaded processes. | `string` | `4.h` |
| `low_max_cpu` | CPU allocation for low-resource processes. | `integer` | `4` |
| `low_max_mem` | Memory allocation for low-resource processes. | `string` | `12.GB` |
| `low_max_time` | Time limit for low-resource processes. | `string` | `4.h` |
| `medium_max_cpu` | CPU allocation for medium-resource processes. | `integer` | `12` |
| `medium_max_mem` | Memory allocation for medium-resource processes. | `string` | `60.GB` |
| `medium_max_time` | Time limit for medium-resource processes. | `string` | `8.h` |
| `high_max_cpu` | CPU allocation for high-resource processes. | `integer` | `25` |
| `high_max_mem` | Memory allocation for high-resource processes. | `string` | `120.GB` |
| `high_max_time` | Time limit for high-resource processes. | `string` | `16.h` |
| `long_max_time` | Extended time limit for long-running processes. | `string` | `20.h` |
| `highmem_max_mem` | Extended memory allocation for memory-intensive processes. | `string` | `200.GB` |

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
| `sourmash_database` | &bull; Path to sourmash database (.rocksdb, .zip, or directory).<br><br>&bull; The pipeline supports using multiple databases separated by spaces (Example: `--sourmash_database “/path/to/db/1 /path/to/db/2 ... ”`).<br>&bull; See [here](https://github.com/tnmquann/profiler_sourmash/wiki/Installation#2-sourmash) for instructions on preparing the database. | `string` | `null` |
| `sourmash_taxonomy_csv` | &bull; Path to taxonomy lineages CSV file for sourmash.<br><br>&bull; You can download these files (identified by the `.lineages.csv` extension) from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/).<br>&bull; The pipeline supports using multiple taxonomy lineages CSV files separated by spaces (Example: `--sourmash_taxonomy_csv “/path/to/csv/1 /path/to/csv/2 ... ”`). | `string` | `null` |
| `sourmash_ksize` | k-mer size for sourmash sketching. | `integer` | `31` |
| `sourmash_thresholdbp` | &bull; Threshold in base pairs for sourmash gather.<br><br>&bull; See [here](https://github.com/sourmash-bio/sourmash/issues/995) for usage details. | `integer` | `50000` |
| `sourmash_output_format` | &bull; sourmash output format.<br><br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/command-line.html#id17) for usage details.<br>&bull; Currently, the pipeline best supports the `csv_summary` format. | `string` | `csv_summary` |
| `sourmash_profile` | &bull; sourmash sketch profile.<br><br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/sourmash-sketch.html#id13) for usage details. | `string` | `dna,k=31,k=51,scaled=1000,abund` |
| `yacht_database` | Path to YACHT database JSON configuration file. | `string` | `null` |
| `yacht_ksize` | k-mer size for YACHT analysis (must match `sourmash_ksize`). | `integer` | `31` |
| `enable_copysketch` | Save batch sketch files to output. | `boolean` | `true` |
| `enable_copysketch_singles` | Save individual single sketch files to output. | `boolean` | `true` |
| `enable_copymergedseqs` | Copy merged sequences to output. | `boolean` | `true` |
| `enable_copyintermediate` | Copy intermediate files to output. | `boolean` | `true` |

#### Read-based ARGs analysis <a name="read-based-args-analysis"></a>

Options for antimicrobial resistance gene identification using `rgi_bwt`.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `enable_rgi_bwt` | Enable `rgi_bwt` analysis for antimicrobial resistance genes. | `boolean` | `false` |
| `rgi_aligner` | &bull; RGI aligner (`kma`, `bowtie2`, `bwa`).<br><br>&bull; The default and recommended read aligner is [KMA](https://bitbucket.org/genomicepidemiology/kma/src/master) due to its documented [better performance for redundant databases](https://pubmed.ncbi.nlm.nih.gov/30157759/) such as CARD. | `string` | `kma` |
| `rgi_include_wildcard` | &bull; Include wildcard variants in RGI.<br><br>&bull; *Modifies tool parameter(s): `--include_wildcard`*.<br>&bull; If using a custom CARD database, the CARD-R database must also be downloaded to use this option. | `boolean` | `true` |
| `rgi_include_other_models` | &bull; Include other model types in RGI.<br><br>&bull; *Modifies tool parameter(s): `--include_other_models`*.<br>&bull; If using a custom CARD database, the CARD-R database must also be downloaded to use this option. | `boolean` | `false` |
| `rgi_bwt_args` | Additional RGI BWT arguments. | `string` | `--local --clean` |
| `rgi_preparecarddb_dir` | &bull; Directory for RGI database.<br><br>&bull; See [here](https://github.com/tnmquann/profiler_sourmash/wiki/Installation#4-card-database-for-rgi_bwt) for manual CARD database setup instructions. | `string` | `null` |
| `rgi_preparecarddb_args` | Additional RGI preparecarddb arguments. | `string` | `null` |
| `rgi_bwt_prefix` | Custom prefix for RGI bwt outputs. | `string` | `null` |

### Assembly-based sub-workflow <a name="assembly-based-sub-workflow"></a>

#### Assembly options <a name="assembly-options"></a>

Options controlling assembly workflows and read mapping.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_megahit` | Skip MEGAHIT assembly. | `boolean` | `false` |
| `skip_spades` | Skip metaSPAdes assembly. | `boolean` | `false` |
| `skip_quast` | Skip metaQUAST assembly quality assessment. | `boolean` | `false` |
| `megahit_options` | &bull; Additional command-line options to pass to MEGAHIT.<br><br>&bull; Example: adjusting presets (e.g. `--presets meta-large`), k-mers (e.g. `-k 21,33,55,77`) or adding other [advanced options](https://github.com/voutcn/megahit#advanced-usage).<br>&bull; Example usage: `--megahit_options “--presets meta-large”`. | `string` | `null` |
| `spades_options` | &bull; Additional command-line options to pass to SPAdes.<br><br>&bull; Example: adjusting k-mers (“-k 21,33,55,77”) or adding [advanced options](https://github.com/ablab/spades#advanced-options).<br>&bull; Example usage: `--spades_options “-k 21,33,55,77”`. | `string` | `null` |
| `megahit_fix_cpu_1` | &bull; Force MEGAHIT to use a single CPU.<br><br>&bull; MEGAHIT only generates reproducible results when run single-threaded.<br>&bull; Do not change the number of CPUs for the `megahit` process with a custom config file when using this parameter. | `boolean` | `false` |
| `spades_fix_cpus` | &bull; Set a fixed number of CPUs for SPAdes when >= 0.<br><br>&bull; SPAdes is designed to be deterministic for a given number of threads.<br>&bull; Do not change the number of CPUs for the `spades` process with a custom config file when using this parameter. | `integer` | `-1` |
| `skip_binning_bamabund` | Skip mapping reads to assemblies for binning. | `boolean` | `false` |
| `binprepare_mappertool` | Mapper tool for binning preparation (`bowtie2`, `bwamem2`). | `string` | `bowtie2` |
| `bowtie2_mode` | Bowtie2 alignment mode (e.g., '--very-sensitive'). | `string` | `null` |
| `save_assembly_mapped_reads` | Save BAM and BAI files from read mapping. | `boolean` | `true` |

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
| `annotation_pyrodigal_singlemode` | &bull; Use single-genome mode for long sequences.<br><br>&bull; *Modifies tool parameter(s): `-p`*. | `boolean` | `false` |
| `annotation_pyrodigal_closed` | &bull; Disallow partial genes on contig edges, resulting in closed ends.<br><br>&bull; Should only be activated for genomes where it is sure the first and last bases of the sequence(s) do not fall inside a gene.<br>&bull; Run together with `-p single`.<br>&bull; *Modifies tool parameter(s): `-c`*. | `boolean` | `false` |
| `annotation_pyrodigal_transtable` | Translation table.<br><br>&bull; All possible genetic code translation tables can be found [here](https://en.wikipedia.org/wiki/List_of_genetic_codes).<br>&bull; The default is set at 11, which is used for standard Bacteria/Archeal.<br>&bull; *Modifies tool parameter(s): `-g`*. | `integer` | `11` |
| `annotation_pyrodigal_forcenonsd` | Forces Pyrodigal to a full scan for motifs rather than activating the Shine-Dalgarno RBS finder.<br><br>&bull; *Modifies tool parameter(s): `-n`*. | `boolean` | `false` |
| `annotation_pyrodigal_usespecialstopcharacter` | Append asterisks (*) as stop codon.<br><br>&bull; *Modifies tool parameter(s): `--no-stop-codon`*. | `boolean` | `false` |
| **Prokka (General)** | | | |
| `annotation_prokka_singlemode` | Use genome-length optimised mode.<br><br>&bull; By default, Prokka’s `--metagenome` mode is used in the pipeline to improve the gene prediction of highly fragmented metagenomes.<br>&bull; By specifying this parameter Prokka will instead use its default mode that is optimised for singular ‘complete’ genome sequences. | `boolean` | `false` |
| `annotation_prokka_rawproduct` | Suppress default clean-up of annotations to standardise them to Genbank/ENA conventions.<br><br>&bull; ‘Vague names’ are set to ‘hypothetical proteins’, ‘possible/probable/predicted’ are set to ‘putative’ and ‘EC/CPG and locus tag ids’ are removed.<br>&bull; *Modifies tool parameter(s): `--rawproduct`*. | `boolean` | `false` |
| `annotation_prokka_kingdom` | Prokka kingdom (Bacteria: default, Archaea, Mitochondria, Viruses).<br><br>&bull; *Modifies tool parameter(s): `--kingdom`*. | `string` | `Bacteria` |
| `annotation_prokka_gcode` | Prokka genetic code.<br><br>&bull; All possible genetic codes (1-25) used for gene annotation can be found [here](https://en.wikipedia.org/wiki/List_of_genetic_codes).<br>&bull; This flag is required if the flag `--kingdom` is assigned.<br>&bull; *Modifies tool parameter(s): `--gcode`*. | `integer` | `11` |
| `annotation_prokka_cdsrnaolap` | Allow tRNA to overlap CDS.<br><br>&bull; *Modifies tool parameter(s): `--cdsrnaolap`*. | `boolean` | `false` |
| `annotation_prokka_rnammer` | Use RNAmmer for rRNA prediction.<br><br>&bull; Activates [RNAmmer](https://services.healthtech.dtu.dk/service.php?RNAmmer-1.2) instead of the Prokka default [Barrnap](https://github.com/tseemann/barrnap) for rRNA prediction.<br>&bull; *Modifies tool parameter(s): `--rnammer`*. | `boolean` | `false` |
| `annotation_prokka_mincontiglen` | Minimum contig size for annotation (bp).<br><br>&bull; The Prokka developers recommend that this should be ≥ 200 bp, if you plan to submit such annotations to NCBI.<br>&bull; *Modifies tool parameter(s): `--mincontiglen`*. | `integer` | `1` |
| `annotation_prokka_evalue` | E-value cut-off for Prokka similarity searches.<br><br>&bull; *Modifies tool parameter(s): `--evalue`*. | `number` | `0.000001` |
| `annotation_prokka_coverage` | Minimum coverage percentage for Prokka annotation.<br><br>&bull; This must be set between 0-100.<br>&bull; *Modifies tool parameter(s): `--coverage`*. | `integer` | `80` |
| `annotation_prokka_compliant` | Force Genbank/ENA/DDJB compliance.<br><br>&bull; This is activated in combination with `--centre [X]` when contig headers supplied by the user are non-conforming.<br>&bull; This flag activates `--genes --mincontiglen 200`.<br>&bull; *Modifies tool parameter(s): `--compliant`*. | `boolean` | `true` |
| `annotation_prokka_addgenes` | Add gene features for each CDS hit.<br><br>&bull; *Modifies tool parameter(s): `--addgene`*. | `boolean` | `false` |
| `annotation_prokka_retaincontigheaders` | Retain contig names.<br><br>&bull; This parameter allows prokka to retain the original contig names by activating `PROKKA`’s `--force` flag.<br>&bull; If set to `false`, it activates `PROKKA`’s flags `--locus-tag PROKKA --centre CENTER`. | `boolean` | `false` |
| **geNomad** | | | |
| `genomad_db` | Path to local geNomad database.<br><br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `save_genomad_db` | Save downloaded geNomad database. | `boolean` | `true` |
| `skip_genomad_e2e` | Skip geNomad virus/plasmid identification. | `boolean` | `false` |
| `genomad_min_score` | Minimum score to flag a sequence as virus or plasmid in [post-classification filtering](https://portal.nersc.gov/genomad/post_classification_filtering.html).<br><br>&bull; *Modifies tool parameter(s): `--min-score`*. | `number` | `0.7` |
| `genomad_splits` | Splits the marker database into smaller chuncks and searches each of them independently to prevent running out of memory.<br><br>&bull; *Modifies tool parameter(s): `--splits`*. | `integer` | `1` |
| `genomad_e2e_options` | Additional command-line options for geNomad.<br><br>&bull; Defaults to enabling [genomad’s score calibration algorithm](https://portal.nersc.gov/genomad/score_calibration.html), which uses sample composition data to estimate the true underlying probabilities. | `string` | `--enable-score-calibration` |
| **skani** | | | |
| `skani_db` | Path to skani database.<br><br>&bull; Defaults to **no** automatic download if this parameter is not provided.<br>&bull; See available databases [here](https://github.com/tnmquann/profiler_sourmash/wiki/Installation#6-skani). | `string` | `null` |
| `skip_skani_search` | Skip skani ANI-based classification. | `boolean` | `true` |
| `skani_search_options` | Additional skani arguments. | `string` | `null` |
| **Tiara** | | | |
| `skip_tiara_contigqc` | Skip Tiara domain classification for contigs. | `boolean` | `false` |
| `tiara_min_length` | Minimum contig length for Tiara to use for domain classification.<br><br>&bull; For accurate classification, should be longer than 3000 bp. | `integer` | `3000` |

#### Binning options <a name="binning-options"></a>

Options for metagenomic binning, refinement, and post-processing.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_binning` | Skip the entire binning workflow. | `boolean` | `false` |
| `min_contig_size` | Minimum contig size for binning (bp).<br><br>&bull; For forwarding into downstream analysis, i.e. QUAST and BUSCO. | `integer` | `1500` |
| `min_length_unbinned_contigs` | Minimal length of contigs that are not part of any bin but treated as individual genome.<br><br>&bull; Contigs that do not fulfill the thresholds of `--min_length_unbinned_contigs` and `--max_unbinned_contigs` are pooled for downstream analysis and reporting.<br>&bull; Contigs that also do not fullfill `--min_contig_size` are not considered further. | `integer` | `1000000` |
| `max_unbinned_contigs` | Maximal number of contigs that are not part of any bin but treated as individual genome.<br><br>&bull; Contigs that do not fulfill the thresholds of `--min_length_unbinned_contigs` and `--max_unbinned_contigs` are pooled for downstream analysis and reporting.<br>&bull; Contigs that also do not fullfill `--min_contig_size` are not considered further. | `integer` | `100` |
| **Binning tools** | | | |
| `skip_concoct` | Skip CONCOCT binning.<br><br>&bull; This option should be enabled for complex or shallow metagenomes to reduce runtime. | `boolean` | `true` |
| `skip_vamb` | Skip VAMB binning.<br><br>&bull; This option should be enabled for complex or shallow metagenomes to reduce runtime. | `boolean` | `true` |
| `skip_metabat2` | Skip MetaBAT2 binning. | `boolean` | `false` |
| `skip_maxbin2` | Skip MaxBin2 binning. | `boolean` | `false` |
| `skip_comebin` | Skip COMEBin binning. | `boolean` | `false` |
| `skip_semibin` | Skip SemiBin2 binning. | `boolean` | `false` |
| `metabat_rng_seed` | Random seed for MetaBAT2.<br><br>&bull; MetaBAT2 is run by default with a fixed seed within this pipeline, thus producing reproducible results.<br>&bull; Set the parameter to 0 to use a random seed. | `integer` | `1` |
| `semibin_environment` | Pre-trained model for SemiBin2 for single sample assemblies.<br><br>&bull; See the list of pre-trained models [here](https://github.com/BigDataBiology/SemiBin/tree/v2.2.1#:~:text=The%20following%20environments%20are%20supported%3A). | `string` | `human_gut` |
| **Refinement/Ensemble binners** | | | |
| `skip_binning_refinement` | Skip binning refinement workflow. | `boolean` | `false` |
| `refine_tool` | Tool for bin refinement (`dastool`, `binette`). | `string` | `binette` |
| `refine_bins_dastool_threshold` | Score threshold for single-copy gene selection algorithm to keep selecting bins, with a value ranging from 0-1.<br><br>&bull; *Modifies tool parameter(s): `--score_threshold`*. | `number` | `0.5` |
| `refine_bins_binette_contamination_weight` | Binette contamination weight.<br><br>&bull; Bin are scored as follow: `Completeness - weight * Contamination`.<br>&bull; A low contamination_weight favor complete bins over low contaminated bins.<br>&bull; *Modifies tool parameter(s): `--contamination_weight`*. | `number` | `5` |
| `refine_bins_binette_min_completeness` | Binette minimum completeness threshold for final bin selections.<br><br>&bull; *Modifies tool parameter(s): `--min_completeness`*. | `number` | `40` |
| **Post-binning** | | | |
| `postbinning_input` | Specify which binning output is sent for downstream annotation, taxonomic classification, bin quality control etc. (`raw_bins_only`, `refined_bins_only`, `both`).<br><br>&bull; `raw_bins_only`: only bins (and unbinned contigs) from the binners.<br>&bull; `refined_bins_only`: only bins (and unbinned contigs) from the bin refinement step.<br>&bull; `both`: bins and unbinned contigs from both the binning and bin refinement steps. | `string` | `both` |
| `exclude_unbins_from_postbinning` | Exclude unbinned contigs from downstream analysis.<br><br>&bull; If you’re not interested in assemby results that are not considered ‘genome level’, excluding unbinned contigs can greatly speed up downstream steps such as Prokka. | `boolean` | `false` |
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
| `busco_db` | Path to BUSCO database.<br><br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `busco_db_lineage` | BUSCO lineage dataset.<br><br>&bull; Name of the BUSCO `*_odb10` or `*_odb12` lineage to check against.<br>&bull; Additionally supports ‘auto’, ‘auto_prok’ and ‘auto_euk’ for automatic lineage selection mode. | `string` | `auto` |
| `save_busco_db` | Save downloaded BUSCO database. | `boolean` | `false` |
| `busco_clean` | Clean up BUSCO temporary files. | `boolean` | `true` |
| **CheckM** | | | |
| `checkm_db` | Path to CheckM database.<br><br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `checkm_download_url` | URL for CheckM database download. | `string` | `https://zenodo.org/records/7401545/files/checkm_data_2015_01_16.tar.gz` |
| `save_checkm_data` | Save downloaded CheckM database. | `boolean` | `false` |
| **CheckM2** | | | |
| `checkm2_db` | Path to CheckM2 database.<br><br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
| `checkm2_db_version` | Zenodo record ID for CheckM2 database. | `integer` | `14897628` |
| `save_checkm2_data` | Save downloaded CheckM2 database. | `boolean` | `false` |
| **GUNC** | | | |
| `run_gunc` | Run GUNC chimera detection. | `boolean` | `false` |
| `gunc_database_type` | GUNC database type (`progenomes`, `gtdb`). | `string` | `progenomes` |
| `gunc_db` | Path to GUNC database.<br><br>&bull; Defaults to automatic download if this parameter is not provided. | `string` | `null` |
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
| `prokka_bins_with_compliance` | &bull; Enable compliance mode for NCBI/ENA submission.<br><br>&bull; Sometimes Prokka will complain that your contig names are too long and fail. This particularly happens with metaSPAdes assemblies. | `boolean` | `false` |
| `prokka_bins_compliance_centre` | Sequencing centre ID for compliance mode for making NCBI Genbank/ENA compatible annotation files (required when specifying `--prokka_with_compliance`). | `string` | `null` |
| **Bakta** | | | |
| `annotation_bakta_db` | Path to Bakta database. | `string` | `null` |
| `annotation_bakta_db_downloadtype` | Bakta database type (`full`, `light`). | `string` | `full` |
| `save_bakta_db` | Save downloaded Bakta database. | `boolean` | `true` |
| `annotation_bakta_singlemode` | Use the default genome-length optimised mode (rather than the metagenome mode).<br><br>&bull; By default, Bakta’s `--meta` mode is used in the pipeline to improve the gene prediction of highly fragmented metagenomes. | `boolean` | `false` |
| `annotation_bakta_mincontiglen` | Minimum contig length for Bakta (bp).<br><br>&bull; If run with `--annotation_bakta_compliant`, the minimum contig length must be set to 200.<br>&bull; *Modifies tool parameter(s): `--min-contig-length`*. | `integer` | `1` |
| `annotation_bakta_translationtable` | Translation table for Bakta annotation.<br><br>&bull; All possible genetic codes (1-25) used for gene annotation can be found [here](https://en.wikipedia.org/wiki/List_of_genetic_codes).<br>&bull; *Modifies tool parameter(s): `--translation-table`*. | `integer` | `11` |
| `annotation_bakta_gram` | Gram staining for Bakta annotation (`+`, `-`, `?`).<br><br>&bull; *Modifies tool parameter(s): `--gram`*. | `string` | `?` |
| `annotation_bakta_complete` | All sequences are complete replicons.<br><br>&bull; *Modifies tool parameter(s): `--complete`*. | `boolean` | `false` |
| `annotation_bakta_renamecontigheaders` | Rename contig headers.<br><br>&bull; *Modifies tool parameter(s): `--keep-contig-headers`*. | `boolean` | `false` |
| `annotation_bakta_compliant` | Force GenBank/ENA/DDBJ compliance.<br><br>&bull; CDS without any attributed hits and those without gene symbols or product descriptions different from hypothetical will be marked as ‘hypothetical’.<br>&bull; When activated the `--min-contig-length` will be set to 200.<br>&bull; *Modifies tool parameter(s): `--compliant`*. | `boolean` | `false` |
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
| `annotation_bakta_hmms` | Custom HMM models.<br><br>&bull; Bakta accepts user-provided trusted HMMs via `--hmms` in HMMER’s text format.<br>&bull; If set, Bakta will adhere to the *trusted cutoff* specified in the HMM header.<br>&bull; In addition, a max. evalue threshold of 1e-6 is applied. | `string` | `null` |

#### Bin classification options <a name="bin-classification-options"></a>

Options for taxonomic classification of bins.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `skip_bin_classification` | Skip bin taxonomic classification. | `boolean` | `false` |

This step uses sourmash-related parameters from read-based taxonomic profiling.

| Parameter | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `sourmash_database` | Path to sourmash database (.rocksdb, .zip, or directory).<br><br>&bull; The pipeline supports using multiple databases separated by spaces (Example: `--sourmash_database “/path/to/db/1 /path/to/db/2 ... ”`).<br>&bull; See [here](https://github.com/tnmquann/profiler_sourmash/wiki/Installation#2-sourmash) for instructions on preparing the database. | `string` | `null` |
| `sourmash_taxonomy_csv` | Path to taxonomy lineages CSV file for sourmash.<br><br>&bull; You can download these files (identified by the `.lineages.csv` extension) from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/).<br>&bull; The pipeline supports using multiple taxonomy lineages CSV files separated by spaces (Example: `--sourmash_taxonomy_csv “/path/to/csv/1 /path/to/csv/2 ... ”`). | `string` | `null` |
| `sourmash_ksize` | k-mer size for sourmash sketching. | `integer` | `31` |
| `sourmash_thresholdbp` | Threshold in base pairs for sourmash gather.<br><br>&bull; See [here](https://github.com/sourmash-bio/sourmash/issues/995) for usage details. | `integer` | `50000` |
| `sourmash_output_format` | sourmash output format.<br><br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/command-line.html#id17) for usage details.<br>&bull; Currently, the pipeline best supports the `csv_summary` format. | `string` | `csv_summary` |
| `sourmash_profile` | sourmash sketch profile.<br><br>&bull; See [here](https://sourmash.readthedocs.io/en/latest/sourmash-sketch.html#id13) for usage details. | `string` | `dna,k=31,k=51,scaled=1000,abund` |