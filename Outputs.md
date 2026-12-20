## Output folders at a glance <a name="output-folders-at-a-glance"></a>

All paths are relative to `--outdir`. Click a route to see its folders; the sections below describe every file.

<details>
<summary><b>Read-based subworkflow</b></summary>

```text
outdir/
├── Databases/
│   └── RGI/
├── Preprocess/
│   ├── Merged_sequences/
│   └── QC/
│       ├── Raw_reads/
│       ├── Remove_HostGenome/
│       └── Trimming/
├── Remove_HostGenome/
├── Trimming/
├── Readbased_Analysis/
│   ├── rgi_bwt/
│   ├── Post_processing/
│   │   ├── <batch-prefix>_default/
│   │   ├── <batch-prefix>_phyloseq/
│   │   ├── <batch-prefix>_taxburst/
│   │   ├── <batch-prefix>_rgi_bwt/
│   │   └── <sample_id>/
│   │       ├── default/
│   │       ├── phyloseq/
│   │       ├── taxburst/
│   │       └── rgi_bwt/
│   ├── sylph/                  (--readbased_taxotools sylph)
│   │   ├── profile/  sylphtax/  phyloseq/
│   │   └── <batch-prefix>_sylphtax_<datatype>.tsv
│   └── Sourmash-YACHT/
│       ├── final_results/
│       ├── fastmultigather/
│       ├── reads_collected/
│       ├── sketches/
│       │   ├── single_sketches/
│       │   └── batch.batch.manysketch.zip
│       ├── taxannotate/
│       ├── taxmetagenome/
│       └── yacht_results/
```

</details>



<details>
<summary><b>Assembly-based subworkflow</b></summary>

```text
outdir/
├── Databases/
│   ├── genomad/
│   ├── Bakta/
│   ├── CheckM/
│   ├── CheckM2/
│   ├── GUNC/
│   ├── BUSCO/
│   ├── AMRFinderPlus/   # bacterial downstream downloads (--save_<tool>_db)
│   ├── RGI/
│   ├── ResFinder/
│   ├── DeepARG/
│   ├── VirulenceFinder/
│   └── ParaType/
├── Preprocess/
│   ├── Merged_sequences/
│   └── QC/
│       ├── Raw_reads/
│       ├── Remove_HostGenome/
│       └── Trimming/
├── Remove_HostGenome/
├── Trimming/
├── Assembly/
│   ├── MEGAHIT/
│   ├── QC-MEGAHIT/
│   ├── QC-SPAdes/
│   └── SPAdes/
├── Binning/
│   ├── Annotation/
│   │   ├── Prokka/
│   │   └── Bakta/
│   ├── Binette/
│   ├── DASTool/
│   ├── COMEBin/
│   ├── MaxBin2/
│   ├── MetaBAT2/
│   ├── SemiBin2/
│   ├── CONCOCT/
│   ├── VAMB/
│   ├── depths/
│   ├── mapping/
│   └── QC/
│       ├── AssemblyStats/
│       ├── CheckM/
│       ├── CheckM2/
│       ├── QUAST/
│       ├── GUNC/
│       └── BUSCO/
├── ContigsAnalysis/
│   ├── annotation/
│   │   ├── Prokka/
│   │   └── pyrodigal/
│   ├── contig_stats/
│   ├── coverage/
│   ├── genomad/
│   └── skani/
├── Taxonomy/
│   ├── sourmash/
│   ├── GTDB-Tk/         (--bin_classifier gtdbtk)
│   └── Tiara/
├── Bacterial_Analysis/  (--genome_input or --enable_bacterial_downstream; see above)
├── MultiQC/
└── pipeline_info/
```

</details>


<details>
<summary><b>Bacterial genome analysis</b></summary>

```text
Bacterial_Analysis/
├── routing/          bacterial_routing_manifest.tsv, excluded_genomes.tsv, unresolved_genomes.tsv
├── amr/
│   ├── amrfinderplus/ abricate/ rgi/ resfinder/ deeparg/
│   ├── hamronization/          <genome_id>.<tool>_hamronized.tsv
│   ├── argnorm/                <genome_id>.<tool>_hamronized_argnorm.tsv
│   ├── hamronization_summary/  amr_summary.tsv, amr_summary_argnorm.tsv
│   └── summary/                <prefix>_{amrfinderplus,abricate,rgi,resfinder,pointfinder,disinfinder,deeparg}.tsv
├── general_typing/
│   ├── mlst/ virulencefinder/ plasmidfinder/
│   └── summary/                <prefix>_{mlst,virulencefinder,plasmidfinder}.tsv
├── klebsiella/
│   ├── kleborate/
│   └── summary/                <prefix>_kleborate.tsv
└── salmonella/
    ├── sistr/ seqsero2/ genotyphi/ paratype/ routing/
    └── summary/                <prefix>_{sistr,seqsero2,genotyphi,paratype,salmonella_typing}.tsv
```

</details>

### Where are the main results?

| Result | Folder |
| :--- | :--- |
| **Report of the whole run** | `MultiQC/<prefix>_multiqc_report.html` |
| Taxonomic profiles (sourmash + YACHT) | `Readbased_Analysis/Sourmash-YACHT/final_results/` |
| Taxonomic profiles (sylph) | `Readbased_Analysis/sylph/` |
| phyloseq / taxburst / standard tables | `Readbased_Analysis/Post_processing/` |
| AMR genes in reads | `Readbased_Analysis/rgi_bwt/` |
| Assemblies and their QC | `Assembly/<assembler>/` |
| Contig annotation, plasmids/viruses, domains | `ContigsAnalysis/` |
| Bins (MAGs) and their QC | `Binning/<binner or refiner>/`, `Binning/QC/` |
| Bin taxonomy | `Taxonomy/` |
| Typing and AMR of bacterial genomes | `Bacterial_Analysis/` (one `summary/<prefix>_<tool>.tsv` per tool) |
| Tool versions, execution report | `pipeline_info/` |
| Downloaded databases (for reuse) | `Databases/` |

`<prefix>` is the last folder name of `--outdir`.

## Pipeline overview

The pipeline is built using [Nextflow](https://www.nextflow.io/) and processes data using the following steps:
<!-- no toc -->
- [Output folders at a glance](#output-folders-at-a-glance)
- [Sequence preprocessing](#sequence-preprocessing) of input reads, include quality check, trimming and host read removal.
- [Read-based analysis](#read-based-analysis) of preprocessed reads, including taxonomic classification and antimicrobial resistance genes (ARGs) identification.
  - [Taxonomic classification of trimmed reads](#taxonomic-classification-of-trimmed-reads)
  - [Antimicrobial resistance genes (ARGs) read-based analysis](#args-read-based-analysis)
  - [Read-based post-processing](#read-based-post-processing)
  - [sylph read-based profiling](#sylph-read-based-profiling)
- [Assembly-based analysis](#assembly-based-analysis) of preprocessed reads, including:
  - [Assembly](#assembly) of trimmed reads
  - [Contigs analysis](#contigs-analysis) of assemblies
  - [Binning and binning refinement](#binning-and-binning-refinement) of assembled contigs
  - [Bins quality evaluation](#bins-quality-evaluation)
  - [Taxonomic classification of binned genomes](#taxonomic-classification-of-binned-genomes)
  - [Genome annotation of binned genomes](#genome-annotation-of-binned-genomes)
- [Bacterial genome analysis](#bacterial-genome-analysis) of bacterial bins or genome FASTAs: routing, general typing, AMR, *Klebsiella* and *Salmonella* typing.
- [MultiQC report](#multiqc-report) of the whole run.

## Sequence preprocessing

These steps trim away the adapter sequences present in input reads, remove low-quality bases, and discard reads that are too short. It also removes host contaminants. FastQC is run for visualizing the general quality metrics of the sequencing runs before and after trimming.

### FastQC
The pipeline runs FastQC on raw reads (`Raw_reads`) and processed files at each step (`Remove_HostGenome`, `Trimming`) to assess input and output data quality during preprocessing. The pipeline performs trimming and adapter removal first, followed by host genome removal.

<details markdown="1">
<summary>Output files</summary>

- `Preprocess/QC/`
  - `/Raw_reads/[sample_id]/[sample_id]_[1/2]_fastqc.html`: FastQC report, containing quality metrics for your untrimmed raw fastq files
  - `/Remove_HostGenome/[sample_id]/[sample_id]_[1/2]_fastqc.html`: FastQC report, containing quality metrics for your host-removed fastq files.
  - `/Trimming/[sample_id]/[sample_id]_[1/2]_fastqc.html`: FastQC report, containing quality metrics for your trimmed fastq files.

</details>

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) gives general quality metrics about your sequenced reads. It provides information about the quality score distribution across your reads, per base sequence content (%A/T/G/C), adapter contamination and overrepresented sequences. For further reading and documentation see the [FastQC help pages](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/).

### fastp

[fastp](https://github.com/OpenGene/fastp) is an all-in-one fastq preprocessor for read/adapter trimming and quality control. It is used in this pipeline for trimming adapter sequences and discarding low-quality reads. Its output is in the results folder and part of the MultiQC report.

<details markdown="1">
<summary>Output files</summary>

- `Preprocess/Trimming/[sample_id]/`
  - `report/[sample_id].fastp.html`: Interactive report
  - `report/[sample_id].fastp.json`: Report in json format
  - `[sample_id]*.fastq.gz`: Trimmed reads in FASTQ format (automatically saved by default).

</details>

### Host read removal (hostile)

[hostile](https://github.com/bede/hostile) is a tool for removing host sequences from genomic data, improving precision by removing fewer microbial reads than current methods. It supports single or paired FASTQ input, downloads a human reference genome upon first use, and offers privacy through integer read headers. It operates efficiently, requiring 4GB of RAM for short reads and 13GB for long reads. More details and benchmarks are available in the associated paper. Users must provide the `--hostile_ref_name` parameter matching the reference genome name in `--hostile_reference` (if using a custom database) or `--hostile_index` (if allowing the pipeline to automatically select the database).

<details markdown="1">
<summary>Output files</summary>

- `Preprocess/Remove_HostGenome/[sample_id]/`
  - `cleaned_reads/[sample_id]_[1/2].fastp.clean_[1/2].fastq.gz`: Trimmed and host removed reads in FASTQ format.
  - `report/[sample_id].json`: Contains information about the executed processes and the number of removed reads.

</details>

## Read-based analysis
This step includes taxonomic assignment and detection of antimicrobial resistance genes (ARGs) from the preprocessed reads. Users must provide the `--enable_readbase` parameter to enable this step.

### Taxonomic classification of trimmed reads

#### sourmash
[sourmash](https://sourmash.readthedocs.io/en/latest/) is a tool for computing and comparing MinHash sketches of DNA sequences. It is used in this pipeline for taxonomic classification of trimmed reads. This significantly expands the range of operations that can be done quickly and in low memory.

Currently, the pipeline does not automatically download the sourmash database. Users must obtain pre-built databases from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/) or build their own following the instructions [here](https://github.com/tnmquann/microcosm/wiki/Installation#2-sourmash), and provide the `--sourmash_database` and `--sourmash_ksize` parameters corresponding to the database path and its k-mer length.

<details markdown="1">
<summary>Output files</summary>

- `Readbased_Analsysis/Sourmash_YACHT/`
  - `reads_collected/sourmash_csv_collected_mag.csv`: Path to the reads of `[sample_id]`, located in the Nextflow `/work/` cache folder. The CSV header is `name,genome_filename,protein_filename`.
  - `sketches/batch.batch.manysketch.zip`: Result of running `sourmash scripts manysketch`.
  - `sketches/single_sketches/manysketch_output/zip_files/[sample_id]_[ksize].sig.zip`: Result for `[sample_id]` and `[ksize]` extracted from `batch.batch.manysketch.zip`. This profile can be adjusted via the `--sourmash_profile` parameter.
  - `fastmultigather/batch.batch.manysketch_sourmash_gather.csv`: Result of running `sourmash fastmultigather` on `batch.batch.manysketch.zip` with the database provided in `--sourmash_database`. This file contains all raw information returned by `sourmash fastmultigather` for all `[sample_id]`.
  - `taxannotate/batch.batch.manysketch_sourmash_gather.with-lineages.csv.gz`: Result of running `sourmash taxannotate` on `batch.batch.manysketch_sourmash_gather.csv` with the database provided in `--sourmash_taxonomy_csv`. This file contains all raw information returned by `sourmash taxannotate` for all `[sample_id]`.
  - `taxmetagenome/batch.summarized.csv`: Result of running `sourmash taxmetagenome` on `batch.batch.manysketch_sourmash_gather.with-lineages.csv.gz`. This file contains aggregated taxonomic abundance information for all `[sample_id]`.

</details>

#### YACHT
[YACHT](https://github.com/KoslickiLab/YACHT) is a mathematically rigorous hypothesis test for the presence or absence of organisms in a metagenomic sample, based on average nucleotide identity (ANI).

Currently, the pipeline does not automatically download the YACHT database. Users must obtain pre-built databases or build their own following the instructions [here](https://github.com/tnmquann/microcosm/wiki/Installation#3-yacht), and provide the `--yacht_database` and `--yacht_ksize` parameters corresponding to the database path and its k-mer length. The YACHT and sourmash databases must use the same k-mer length and scaled value, and should hold the same genomes (build the gather database from the genomes kept in the YACHT database); otherwise see [YACHT representatives](#yacht-representatives).

<details markdown="1">
<summary>Output files</summary>

- `Readbased_Analsysis/Sourmash_YACHT/`
  - `yacht_results/[sample_id]_yacht.xlsx`: YACHT result for `[sample_id]`.
  - `yacht_results/temp_yacht_results/csv/[sample_id]_min_coverage[min_coveragevalue].csv`: Result from `[sample_id]_yacht.xlsx` split by `[min_coveragevalue]` defined in the `--min_coverage_list` parameter of the YACHT module.
  - `yacht_results/temp_yacht_results/yacht_mergedresults.{xlsx,csv}`: Merged YACHT results by `[sample_id]`.
  - `yacht_results/temp_yacht_results/yacht_merged_processed.csv`: Merged YACHT results by `[sample_id]` and `[min_coveragevalue]`.
  - `final_results/merged_sourmash_yacht.{xlsx,csv}`: Raw merged results from sourmash and YACHT, with the audit columns `yacht_match`, `yacht_representative`, `yacht_representative_ani`.
  - `final_results/merged_sourmash_yacht_removeuncl_mincoverage[coveragevalue].{xlsx,csv}`: Merged results from sourmash and YACHT, processed with thresholds `--remove_unclassified --min_coverage 0.05` in the `PROCESS_READBASED_RESULTS` module.

</details>

#### YACHT representatives

YACHT trains on a dereplicated copy of its database (one genome per group closer than the `ani_thresh` chosen at
`yacht train`), while the sourmash gather database is often the full genome set, so gather can pick a genome YACHT never
saw. Before 2.0.1 such a genome had no YACHT decision, was dropped by `--min_coverage`, and its reads were reported as
unclassified. Since 2.0.1 it is compared with every genome YACHT reported for the same sample (max containment ANI of the
sketches in `<intermediate_files_dir>/signatures/`). Candidates at ANI ≥ the database's `ani_thresh` (read from the
`--yacht_database` JSON) cannot be told apart by YACHT; the one YACHT called at the highest `min_coverage` (then highest
ANI) is the **representative**, and its YACHT decision is copied onto the gather row. The gather genome keeps its own
name, lineage and abundance.

| Column | Meaning |
|:---|:---|
| `yacht_match` | `exact` (same genome in YACHT), `representative` (decision from a YACHT genome at ANI ≥ `ani_thresh`), `none` (no YACHT decision: dropped by `--min_coverage`); empty on YACHT-only and unclassified rows |
| `yacht_representative` | name of the representative YACHT genome |
| `yacht_representative_ani` | max containment ANI between the two |

The task log has one line per sample with the share of gather weight per class (WARNING above 5 % `none`). Advanced:
`--representative_min_ani <value>` through `ext.py_args_script4` (batch) / `ext.py_args` (single-sketch) in a custom
config overrides the threshold; keeping the database's `ani_thresh` avoids false positives.

### Antimicrobial resistance genes (ARGs) read-based analysis

#### RGI_BWT
[rgi_bwt](https://github.com/arpcard/rgi/blob/master/docs/rgi_bwt.rst) tool is a specialized module within the Resistance Gene Identifier (RGI) suite designed to analyze metagenomic reads in FASTQ format by aligning them against the Comprehensive Antibiotic Resistance Database (CARD). It supports popular aligners such as KMA (default), Bowtie2, and BWA to identify antibiotic resistance genes across various model types, including protein homologs, variants, and rRNA mutations. Users can further expand the search to include CARD’s "WildCARD" dataset to capture broader allelic diversity from environmental and clinical samples. The tool generates comprehensive tab-delimited reports at both the allele and gene levels, providing detailed metrics on read mapping, percentage coverage, depth, and SNPs to facilitate in-depth resistome profiling.

<details markdown="1">
<summary>Output files</summary>

- `Readbased_Analsysis/rgi_bwt/[sample_id]/`
  - `[sample_id].allele_mapping_data.{json,txt}`: RGI bwt read mapping results at allele level.
  - `[sample_id].gene_mapping_data.txt`:RGI bwt read mapping results at gene level.
  - `[sample_id].artifacts_mapping_stats.txt`: Statistics for read mapping artifacts.
  - `[sample_id].overall_mapping_stats.txt`: Statistics for overall read mapping results.
  - `[sample_id].reference_mapping_stats.txt`: Statistics for reference matches.

</details>

If `--rgi_preparecarddb_dir` is specified, the output directory will also contain the prepared database.

<details markdown="1">
<summary>Output files</summary>

- `Databases/RGI/`

</details>

### Read-based post-processing

With `--readbased_postprocess all|phyloseq|taxburst|rgi_bwt`, the sourmash + YACHT results are converted into ready-to-use tables (`bin/py_scripts/read_based/post_processing.py`). Filters are set with `--readbased_postprocess_options` (default `--min_coverage 0.05`). `[prefix]` is the last folder name of `--outdir`.

<details markdown="1">
<summary>Output files</summary>

- `Readbased_Analysis/Post_processing/` (batch mode)
  - `[prefix]_default/[prefix].processed_microcosm.csv`: one standard table (one row per sample and genome, plus a synthetic `unclassified` row per sample); written by `default` and `all`. Abundance columns:
    - `f_weighted_at_rank`: share of the reads (sequence abundance), including `unclassified`.
    - `f_taxonomic_at_rank`: share of the classified genomes (taxonomic abundance) = (`f_weighted_at_rank` / `match_genome_bp`), renormalised per sample; empty for `unclassified`.
    - `match_genome_bp`: genome size estimated by sourmash (`unique_intersect_bp` / `f_match`).
    - `n_unique_kmers`: k-mer pseudo-counts behind `f_weighted_at_rank`.
  - `[prefix]_phyloseq/{otu_table,tax_table,sample_data}.csv`: tables for [`phyloseq`](https://joey711.github.io/phyloseq/) (`otu_table()`, `tax_table()`, `sample_data()`). `otu_table.csv` holds `n_unique_kmers` (`--microcosm_datatype sequence_abundance`, default) or `f_taxonomic_at_rank` without the `unclassified` row (`--microcosm_datatype taxonomic_abundance`).
  - `[prefix]_taxburst/*.taxburst.csv`, `*.taxburst.split.csv`: input tables for `taxburst` charts, merged and per sample.
  - `[prefix]_rgi_bwt/`: RGI bwt gene tables collected over the samples (needs `--enable_rgi_bwt`).
- `Readbased_Analysis/Post_processing/[sample_id]/{default,phyloseq,taxburst,rgi_bwt}/` (single-sketch mode, `--enable_singlesketch`), plus the all-sample aggregates.

</details>

> [!NOTE]
> `taxonomic_abundance` / `f_taxonomic_at_rank` is the share of classified genomes only. Unclassified reads have no genome size, so there is no unclassified row/value in this result (empty in the processed CSV, absent from the phyloseq `otu_table.csv`), and values sum to 100% of the classified part. Use `sequence_abundance` / `f_weighted_at_rank` to see the unclassified fraction. `f_taxonomic_at_rank` is a proportion, not a count: the `taxonomic_abundance` phyloseq table is not suitable for count-based differential abundance tools (DESeq2, ANCOM-BC2, ALDEx2); use `sequence_abundance` (k-mer pseudo-counts) for those.

### sylph read-based profiling

[sylph](https://github.com/bluenote-1577/sylph) profiles the paired reads of each sample directly against a sylph database (`--readbased_taxotools sylph` or `microcosm,sylph`). With `--enable_sylphtax`, [sylph-tax](https://github.com/bluenote-1577/sylph-tax) adds the taxonomy.

<details markdown="1">
<summary>Output files</summary>

- `Readbased_Analysis/sylph/`
  - `profile/[sample_id].tsv`: `sylph profile` output, one row per detected genome (taxonomic and sequence abundance, adjusted ANI, effective coverage).
  - `sylphtax/[sample_id].sylphmpa`: `sylph-tax taxprof` profile (MetaPhlAn-like format; `--enable_sylphtax`).
  - `[prefix]_sylphtax_[datatype].tsv`: clade × sample table merged over the samples (`--sylph_datatype`).
  - `phyloseq/{otu_table,tax_table,sample_data}.csv`: phyloseq tables (`--readbased_postprocess phyloseq|all` with `--enable_sylphtax`).

</details>

## Assembly-based analysis

### Assembly

Trimmed (short) reads are assembled with both megahit and SPAdes.

#### MEGAHIT

[MEGAHIT](https://github.com/voutcn/megahit) is a single node assembler for large and complex metagenomics short reads.

<details markdown="1">
<summary>Output files</summary>

- `Assembly/MEGAHIT/`
  - `MEGAHIT-[sample_id].contigs.fa.gz`: Compressed metagenome assembly in fasta format
  - `MEGAHIT-[sample_id].log`: Log file
- `Assembly/QC-MEGAHIT/[sample_id]/QUAST/`: QUAST files (see [below](#metagenome-qc-with-quast)).

</details>

#### SPAdes

[SPAdes](http://cab.spbu.ru/software/spades/) was originally a single genome assembler that later added support for assembling metagenomes.

<details markdown="1">
<summary>Output files</summary>

- `Assembly/SPAdes/[sample_id]/` (one folder per sample since 2.0.2)
  - `SPAdes-[sample_id].contigs.fa.gz`: Compressed assembled contigs in fasta format
  - `SPAdes-[sample_id].scaffolds.fa.gz`: Compressed assembled scaffolds in fasta format
  - `SPAdes-[sample_id].assembly.gfa.gz`: Compressed assembly graph in gfa format
  - `SPAdes-[sample_id].spades.log`: Log file
  - `params.txt`: SPAdes parameters of the run
  - `assembly_graph_after_simplification.gfa.gz`, `contigs.paths.gz`, `scaffolds.paths.gz`: simplified assembly graph and the graph paths of contigs and scaffolds (skip with `--save_spades_graph false`)
- `Assembly/QC-SPAdes/[sample_id]/QUAST/`: QUAST files (see [below](#metagenome-qc-with-quast)).

</details>

#### Metagenome QC with QUAST

[QUAST](http://cab.spbu.ru/software/quast/) is a tool that evaluates metagenome assemblies by computing various metrics. The QUAST output is also included in the MultiQC report, as well as in the assembly directories themselves.

<details markdown="1">
<summary>Output files</summary>

- `Assembly/QC-[assembler]/[sample_id]/QUAST/` (before 2.0.2: `Assembly/[assembler]/QC/[sample_id]/QUAST/`)
  - `report.*`: QUAST report in various formats, such as html, pdf, tex, tsv, or txt
  - `transposed_report.*`: QUAST report that has been transposed into wide format (tex, tsv, or txt)
  - `quast.log`: QUAST log file
  - `metaquast.log`: MetaQUAST log file
  - `icarus.html`: Icarus main menu with links to interactive viewers
  - `icarus_viewers/contig_size_viewer.html`: Diagram of contigs that are ordered from longest to shortest
  - `basic_stats/cumulative_plot.pdf`: Shows the growth of contig lengths (contigs are ordered from largest to shortest)
  - `basic_stats/GC_content_plot.pdf`: Shows the distribution of GC content in the contigs
  - `basic_stats/[assembler]-[sample_id]_GC_content_plot.pdf`: Histogram of the GC percentage for the contigs
  - `basic_stats/Nx_plot.pdf`: Plot of Nx values as x varies from 0 to 100%.
  - `predicted_genes/[assembler]-[sample_id].rna.gff`: Contig positions for rRNA genes in gff version 3 format
  - `predicted_genes/barrnap.log`: Barrnap log file (ribosomal RNA predictor)

</details>

### Contigs analysis

#### Protein-coding gene prediction
Protein-coding genes are predicted for each assembly.

##### Pyrodigal

[Pyrodigal](https://github.com/althonos/pyrodigal) annotates whole (meta-)genomes by identifying ORFs in a set of genomic DNA sequences. It produces the same results as [Prodigal](https://github.com/hyattpd/Prodigal) while being more resource-optimized, thus faster. Unlike Prodigal, Pyrodigal cannot produce output in GenBank format.

<details markdown="1">
<summary>Output files</summary>

- `ContigsAnalysis/annotation/pyrodigal/`
  - `[assembler]-[sample_id].pyrodigal.gbk.gz`: Annotation in GBK format, containing both sequences and annotations.
  - `[assembler]-[sample_id].pyrodigal.faa.gz`: The protein translation file consists of all the proteins from all the sequences in multiple FASTA format.
  - `[assembler]-[sample_id].pyrodigal.fna.gz`: Nucleotide sequences of the predicted proteins using the DNA alphabet, not mRNA (so you will see 'T' in the output and not 'U').
  - `[assembler]-[sample_id].pyrodigal.score.gz`: Information about all potential genes (with scores).

</details>

##### Prokka

[Prokka](https://github.com/tseemann/prokka) performs whole genome annotation to identify features of interest in a set of (meta-)genomic DNA sequences.

<details markdown="1">
<summary>Output files</summary>

- `ContigsAnalysis/annotation/prokka/`
  - `[assembler]-[sample_id].contigs.prokka.gff`: annotation in GFF3 format, containing both sequences and annotations.
  - `[assembler]-[sample_id].contigs.prokka.gbk`: standard Genbank file derived from the master `.gff`.
  - `[assembler]-[sample_id].contigs.prokka.faa`: protein FASTA file of the translated CDS sequences.
  - `[assembler]-[sample_id].contigs.prokka.fna`: nucleotide FASTA file of the input contig sequences.
  - `[assembler]-[sample_id].contigs.prokka.ffn`: nucleotide FASTA file of all the prediction transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA).
  - `[assembler]-[sample_id].contigs.prokka.sqn`: Sequin file for GenBank submission.
  - `[assembler]-[sample_id].contigs.prokka.fsa`: FASTA file of the input contig sequences, used by “tbl2asn” to create the .sqn file.
  - `[assembler]-[sample_id].contigs.prokka.tbl`: Table file used by “tbl2asn” to create the .sqn file.
  - `[assembler]-[sample_id].contigs.prokka.log`: log file.
  - `[assembler]-[sample_id].contigs.prokka.txt`: statistics relating to the annotated features found.
  - `[assembler]-[sample_id].contigs.prokka.err`: unacceptable annotations - the NCBI discrepancy report.
  - `[assembler]-[sample_id].contigs.prokka.tsv`: tab-delimited feature table.
</details>

#### Contigs classification 

##### geNomad - Mobile genetic elements (MGEs) identification

[geNomad](https://github.com/apcamargo/genomad) identifies viruses and plasmids in sequencing data (isolates, metagenomes, and metatranscriptomes)

<details markdown="1">
<summary>Output files</summary>

- `ContigsAnalysis/geNomad/[assembler]-[sample_id]*/`
  - `[assembler]-[sample_id]*_annotate`
    - `[assembler]-[sample_id]*_taxonomy.tsv`: Taxonomic assignment data
  - `[assembler]-[sample_id]*_aggregated_classification`
    - `[assembler]-[sample_id]*_aggregated_classification.tsv`: Sequence classification in tabular format
  - `[assembler]-[sample_id]*_find_proviruses`
    - `[assembler]-[sample_id]*_provirus.tsv`: Characteristics of proviruses identified by geNomad
  - `[assembler]-[sample_id]*_summary`
    - `[assembler]-[sample_id]*_virus_summary.tsv`: Virus classification summary file in tabular format
    - `[assembler]-[sample_id]*_plasmid_summary.tsv`: Plasmid classification summary file in tabular format
    - `[assembler]-[sample_id]*_viruses_genes.tsv`: Virus gene annotation data in tabular format
    - `[assembler]-[sample_id]*_plasmids_genes.tsv`: Plasmid gene annotation data in tabular format
    - `[assembler]-[sample_id]*_viruses.fna`: Virus nucleotide sequences in FASTA format
    - `[assembler]-[sample_id]*_plasmids.fna`: Plasmid nucleotide sequences in FASTA format
    - `[assembler]-[sample_id]*_viruses_proteins.faa`: Virus protein sequences in FASTA format
    - `[assembler]-[sample_id]*_plasmids_proteins.faa`: Plasmid protein sequences in FASTA format
  - `[assembler]-[sample_id]*.log`: Plain text log file detailing the steps executed by geNomad (annotate, find-proviruses, marker-classification, nn-classification, aggregated-classification and summary)

</details>

##### skani - ANI and aligned fraction
[skani](https://github.com/bluenote-1577/skani) is a high-performance tool for calculating average nucleotide identity (ANI) and aligned fraction (AF) among DNA sequences such as contigs, MAGs, and complete genomes, optimized for comparisons above ~80% ANI. It employs an approximate mapping strategy without base-level alignment, achieving accuracy comparable to BLAST-based methods while being orders of magnitude faster. skani is particularly reliable for incomplete and medium-quality MAGs, reports genome aligned fractions, and supports rapid, memory-efficient searches against large genome databases.

<details markdown="1">
<summary>Output files</summary>

- `ContigsAnalysis/skani/`
  - `[assembler]-[sample_id].skani.tsv`: TSV file containing ANI and AF as predicted by skani.

</details>

##### Tiara - Domain classification

Tiara is a contig classifier that identifies the domain (prokarya, eukarya) of contigs within an assembly. This is used in this pipeline to rapidly and with few resources identify the most likely domain classification of each bin or unbin based on its contig identities.

<details markdown="1">
<summary>Output files</summary>

- `Taxonomy/Tiara/`
  - `[assembler]-[sample_id].tiara.txt` - Tiara output classifications (with probabilities) for all contigs within the specified sample/group assembly
  - `log_[assembler]-[sample_id].txt` - log file detailing the parameters used by the Tiara model for contig classification.
- `Binning/Tiara/tiara_summary.tsv` - Summary of Tiara domain classification for all bins (raw and refined bins, following `--postbinning_input`).

</details>

Typically, you would use `tiara_summary.tsv` as the primary file to see which bins or unbins have been classified to which domains at a glance, whereas the files in `Taxonomy/Tiara` provide classifications for each contig. The domain is a label: bins of every domain go on to bin QC, annotation and classification.

#### Contigs evaluations

##### seqkit_fx2tab
[seqkit_fx2tab](https://github.com/shenwei356/seqkit) is a cross-platform and ultrafast toolkit for FASTA/Q file manipulation. This option is convert FASTA/Q to tabular format, and provide various information, like sequence length, GC content/GC skew.

<details markdown="1">
<summary>Output files</summary>

- `ContigsAnalysis/contig_stats/`
  - `[assembler]-[sample_id].seqkit.txt`: Text file in tabular format.

</details>

##### samtools_coverage
[samtools_coverage](http://www.htslib.org/doc/samtools-coverage.html) computes coverage statistics for contigs based on read alignments in BAM format.

<details markdown="1">
<summary>Output files</summary>

- `ContigsAnalysis/contig_stats/`
  - `[assembler]-[sample_id].coverage.txt`: Text file in tabular format.

</details>

##### Mapping reads against the assemblies
The trimmed, host-removed reads of each sample are mapped **once** to its assembly with [Bowtie2](https://github.com/BenLangmead/bowtie2) (default) or [BWA-MEM2](https://github.com/bwa-mem2/bwa-mem2) (`--binprepare_mappertool bwamem2`). The same sorted BAM is used for the contig coverage above and for the binning depths below, so the BAM files are written only once.

<details markdown="1">
<summary>Output files</summary>

- `Binning/mapping/sorted_bam/[assembler]/[sample_id]/` (`--save_assembly_mapped_reads`, default `true`)
  - `[assembler]-[sample_id].sorted.bam`: reads mapped to the assembly, sorted by position.
  - `[assembler]-[sample_id].sorted.bam.bai`: BAM index.
- `Binning/mapping/bowtie2/log/[assembler]/[sample_id]/*.log`: Bowtie2 mapping logs (also in the MultiQC report).

</details>

### Binning and binning refinement

#### Contig sequencing depth

Sequencing depth per contig and sample is generated by MetaBAT2's `jgi_summarize_bam_contig_depths --outputDepth`. The values correspond to `(sum of exactly aligned bases) / ((contig length)-2*75)`. For example, for two reads aligned exactly with `10` and `9` bases on a 1000 bp long contig the depth is calculated by `(10+9)/(1000-2*75)` (1000bp length of contig minus 75bp from each end, which is excluded).

These depth files are used for downstream binning steps.

<details markdown="1">
<summary>Output files</summary>

- `Binning/depths/contigs/`
  - `[assembler]-[sample_id]-depth.txt.gz`: Sequencing depth for each contig and sample or group, only for short reads.

</details>

#### MetaBAT2

[MetaBAT2](https://bitbucket.org/berkeleylab/metabat) recovers genome bins (that is, contigs/scaffolds that all belongs to a same organism) from metagenome assemblies.

<details markdown="1">
<summary>Output files</summary>

- `Binning/MetaBAT2/`
  - `bins/[assembler]-[binner]-[sample_id].*.fa.gz`: Genome bins retrieved from input assembly
  - `unbinned/[assembler]-[binner]-[sample_id].unbinned.[1-9]*.fa.gz`: Contigs that were not binned with other contigs but considered interesting. By default, these are at least 1 Mbp (`--min_length_unbinned_contigs`) in length and at most the 100 longest contigs (`--max_unbinned_contigs`) are reported

</details>

All the files and contigs in these folders will be assessed by QUAST and BUSCO.

All other files that were discarded by the tool, or from the low-quality unbinned contigs, can be found here.

<details markdown="1">
<summary>Output files</summary>

- `Binning/MetaBAT2/discarded/`
  - `*.lowDepth.fa.gz`: Low depth contigs that are filtered by MetaBAT2
  - `*.tooShort.fa.gz`: Too short contigs that are filtered by MetaBAT2
- `Binning/MetaBAT2/unbinned/discarded/`
  - `*.unbinned.pooled.fa.gz`: Pooled unbinned contigs equal or above `--min_contig_size`, by default 1500 bp.
  - `*.unbinned.remaining.fa.gz`: Remaining unbinned contigs below `--min_contig_size`, by default 1500 bp, but not in any other file.

</details>

All the files in this folder contain small and/or unbinned contigs that are not further processed.

Files in these two folders contain all contigs of an assembly.

#### MaxBin2

[MaxBin2](https://sourceforge.net/projects/maxbin2/) recovers genome bins (that is, contigs/scaffolds that all belongs to a same organism) from metagenome assemblies.

<details markdown="1">
<summary>Output files</summary>

- `Binning/MaxBin2/`
  - `[assembler]-[binner]-[sample_id].summary`: Summary file describing bins' information.
  - `bins/[assembler]-[binner]-[sample_id].*.fa.gz`: Genome bins retrieved from input assembly
  - `unbinned/[assembler]-[binner]-[sample_id].noclass.[1-9]*.fa.gz`: Contigs that were not binned with other contigs but considered interesting. By default, these are at least 1 Mbp (`--min_length_unbinned_contigs`) in length and at most the 100 longest contigs (`--max_unbinned_contigs`) are reported.

</details>

All the files and contigs in these folders will be assessed by QUAST and BUSCO.

<details markdown="1">
<summary>Output files</summary>

- `Binning/MaxBin2/discarded/`
  - `*.tooshort.gz`: Too short contigs that are filtered by MaxBin2
- `Binning/MaxBin2/unbinned/discarded/`
  - `*.noclass.pooled.fa.gz`: Pooled unbinned contigs equal or above `--min_contig_size`, by default 1500 bp.
  - `*.noclass.remaining.fa.gz`: Remaining unbinned contigs below `--min_contig_size`, by default 1500 bp, but not in any other file.

</details>

All the files in this folder contain small and/or unbinned contigs that are not further processed.

Files in these two folders contain all contigs of an assembly.

#### CONCOCT

[CONCOCT](https://github.com/BinPro/CONCOCT) performs unsupervised binning of metagenomic contigs by using nucleotide composition, coverage data in multiple samples and linkage data from paired end reads.

<details markdown="1">
<summary>Output files</summary>

- `Binning/CONCOCT/`
  - `bins/[assembler]-[binner]-[sample_id].*.fa.gz`: Genome bins retrieved from input assembly
  - `stats/[assembler]-[binner]-[sample_id].csv`: Table indicating which contig goes with which cluster bin.
  - `stats/[assembler]-[binner]-[sample_id]*_gt1000.csv`: Various intermediate PCA statistics used for clustering.
  - `stats/[assembler]-[binner]-[sample_id]_*.tsv`: Coverage statistics of each sub-contig cut up by CONCOCT prior in an intermediate step prior to binning. Likely not useful in most cases.
  - `stats/[assembler]-[binner]-[sample_id].log.txt`: CONCOCT execution log file.
  - `stats/[assembler]-[binner]-[sample_id]_*.args`: List of arguments used in CONCOCT execution.

</details>

All the files and contigs in these folders will be assessed by QUAST and BUSCO, if the parameter `--postbinning_input` is not set to `refined_bins_only`.

Note that CONCOCT does not output what it considers 'unbinned' contigs, therefore no 'discarded' contigs are produced here. You may still need to do your own manual curation of the resulting bins.

#### COMEBin

[COMEBin](https://github.com/ziyewang/COMEBin) allows effective binning of metagenomic contigs using COntrastive Multi-viEw representation learning.

<details markdown="1">
<summary>Output files</summary>

- `Binning/COMEBin/`
  - `bins/[assembler]-[binner]-[sample_id]/comebin_res_bins/[assembler]-[binner]-[sample_id].*.fa.gz`: Genome bins retrieved from input assembly.
  - `stats/[assembler]-[binner]-[sample_id]/comebin.log`: COMEBin log file.
  - `stats/[assembler]-[binner]-[sample_id]/comebin_res.tsv`: TSV mapping the output clusters to contigs.
  - `embeddings/[assembler]-[binner]-[sample_id]/{embeddings.npy,covembeddings.npy,embedding_ids.txt}`: contig embeddings, only with `--comebin_save_embeddings`.

</details>

COMEBin needs marker gene "seed" contigs. In a sample dominated by one genome every single-copy marker sits in one copy, no seed set is found and COMEBin 1.0.4 stopped. With `--comebin_seed_fallback` (default `true`, since 2.0.2) the two longest contigs become the seeds and a `WARN: COMEBin marker seeds: none usable` line is written to the task log. COMEBin 1.1.0 lowers its batch size on its own when fewer than 1024 contigs are longer than 1000 bp.

Assemblies with 100 or fewer contigs longer than 1000 bp stop inside COMEBin (its `max_edges` check). The error is ignored, the sample gets no COMEBin bins and the other binners carry on.

All the files and contigs in these folders will be assessed by QUAST and BUSCO, if the parameter `--postbinning_input` is not set to `refined_bins_only`.

Note that COMEBin does not output what it considers 'unbinned' contigs, therefore no 'discarded' contigs are produced here. You may still need to do your own manual curation of the resulting bins.

#### SemiBin2

[SemiBin2](https://github.com/BigDataBiology/SemiBin) is a deep siamese neural network with preset environments (single samples) or self-supervised (multiple samples).

<details markdown="1">
<summary>Output files</summary>

- `Binning/SemiBin2/`
  - `bins/[assembler]-[binner]-[sample_id]_._*.fa.gz`: Genome bins retrieved from input assembly.
  - `log/[assembler]-[binner]-[sample_id].SemiBinRun.log`: Log file.

</details>

All the files and contigs in these folders will be assessed by QUAST and binning QC tools, if the parameter `--postbinning_input` is not set to `refined_bins_only`.

Note that SemiBin2 does not output what it considers 'unbinned' contigs, therefore no 'discarded' contigs are produced here. You may still need to do your own manual curation of the resulting bins.

#### VAMB
[VAMB](https://github.com/RasmussenLab/vamb) is a variational autoencoder for metagenomic binning which feeds kmer composition and abundance into a variational autoencoder and clusters the embedding to form bins representing individual genomes.

<details markdown="1">
<summary>Output files</summary>

- `Binning/VAMB/`
  - `bins/[assembler]-[binner]-[sample_id]/bins/[assembler]-[binner]-[sample_id].*.fa.gz`: Genome bins retrieved from input assembly (`.fna.gz` in 2.0.1 and in the first 2.0.2).
  - `stats/[assembler]-[binner]-[sample_id]/vae_clusters_metadata.tsv`: TSV describing the metadata of the output bin clusters.
  - `stats/[assembler]-[binner]-[sample_id]/vae_clusters_split.tsv`: TSV defining the output bin clusters if binsplitting enabled.
  - `stats/[assembler]-[binner]-[sample_id]/vae_clusters_unsplit.tsv`: TSV defining the output bin clusters without binsplitting.
  - `stats/[assembler]-[binner]-[sample_id]/log.txt`: VAMB log file.
  - `trainedfiles/[assembler]-[binner]-[sample_id]/latent.npz`: Numpy array of the latent embedding of the contigs.
  - `trainedfiles/[assembler]-[binner]-[sample_id]/abundance.npz`: Numpy array of the abundance of the contigs.
  - `trainedfiles/[assembler]-[binner]-[sample_id]/composition.npz`: Numpy array of the kmer composition of the contigs.

</details>

VAMB writes a cluster as a bin only when it is at least `--vamb_minfasta` bp long (default 200000 since 2.0.2, like the other binners; 2.0.1 wrote every cluster).

Note that VAMB does not output what it considers 'unbinned' contigs, therefore no 'discarded' contigs are produced here. You may still need to do your own manual curation of the resulting bins.

#### DAS Tool

[DAS Tool](https://github.com/cmks/DAS_Tool) is an automated binning refinement method that integrates the results of a flexible number of binning algorithms to calculate an optimized, non-redundant set of bins from a single assembly. nf-core/mag uses this tool to attempt to further improve bins based on combining the MetaBAT2 and MaxBin2 binning output, assuming sufficient quality is met for those bins.

DAS Tool will remove contigs from bins that do not pass additional filtering criteria, and will discard redundant lower-quality output from binners that represent the same estimated 'organism', until the single highest quality bin is represented.

> ⚠️ If DAS Tool does not find any bins passing your selected threshold it will exit with an error. Therefore you will not find files in the `Binning/DASTool/` results directory for that particular sample.

<details markdown="1">
<summary>Output files</summary>

- `Binning/DASTool/`
  - `[assembler]-[sample_id]_allBins.eval`: Tab-delimited description with quality and completeness metrics for the input bin sets. Quality and completeness are estimated by DAS TOOL using a scoring function based on the frequency of bacterial or archaeal reference single-copy genes (SCG). Please see note at the bottom of this section on file names.
  - `[assembler]-[sample_id]_DASTool_summary.tsv`: Tab-delimited description with quality and completeness metrics for the refined output bin sets.
  - `[assembler]-[sample_id]_DASTool_contig2bin.tsv`: File describing which contig is associated to which bin from the input binners.
  - `[assembler]-[sample_id]_DASTool.log`: Log file from the DAS Tool run describing the command executed and additional runtime information.
  - `[assembler]-[sample_id].seqlength`: Tab-delimited file describing the length of each contig.
  - `bins/[assembler]-[binner]Refined-[sample_id].*.fa`: Refined bins in fasta format.
  - `unbinned/[assembler]-DASToolUnbinned-[sample_id].*.fa`: Unbinned contigs from bin refinement in fasta format.

</details>

By default, both the raw bins (and unbinned contigs) from the actual binning methods and the binning refinement with DAS Tool will be used for downstream bin quality control, annotation and taxonomic classification. The parameter `--postbinning_input` can be used to change this behaviour.

⚠️ Due to ability to perform downstream QC of both raw and refined bins in parallel (via `--postbinning_input)`, bin names in DAS Tools's `*_allBins.eval` file will include `Refined`. However for this particular file, they _actually_ refer to the 'raw' input bins. The pipeline renames the input files prior to running DASTool to ensure they can be disambiguated from the original bin files in the downstream QC steps.

#### Binette

[Binette](https://github.com/genotoul-bioinfo/Binette) is a fast and accurate bioinformatics tool developed for binning refinement in metagenomics. It is designed to construct high-quality Metagenome-Assembled Genomes (MAGs) by combining and refining the outputs from multiple binning tools. By creating new "hybrid bins" through set operations—such as intersections, differences, and unions—and evaluating their quality using CheckM2, Binette ensures the selection of the most complete and least contaminated genomic bins. It offers significant improvements over existing solutions like metaWRAP by providing enhanced processing speed and supporting an unlimited number of input bin sets, making it a powerful choice for researchers working with complex microbial genomic data.

Binette will remove contigs from bins that do not pass additional filtering criteria, and will discard redundant lower-quality output from binners that represent the same estimated 'organism', until the single highest quality bin is represented.

> ⚠️ Binette requires CheckM2 database to proceed. Please provide the `--checkm2_db` parameter with the path to a pre-prepared CheckM2 database.

> ⚠️ If Binette does not find any bins passing your selected threshold it will exit with an error. Therefore you will not find files in the `Binning/Binette/` results directory for that particular sample.

<details markdown="1">
<summary>Output files</summary>

- `Binning/Binette/`
  - `stats/[assembler]-Binette-[sample_id]_final_bins_quality_reports.tsv`: Tab-delimited description with quality and completeness metrics for the refined output bin sets.
  - `stats/[assembler]-Binette-[sample_id]_final_contig_to_bin.tsv`: Contig-to-bin table of the refined bins.
  - `stats/[assembler]-Binette-[sample_id]_input_bins_quality_reports/[assembler]-BinetteRefined-[sample_id].input_bins_*.[assembler]-[binner]-[sample_id].tsv`: Quality reports for the input bin sets.
  - `bins/[assembler]-BinetteRefined-[sample_id]_bin[N].fa`: Refined bins in fasta format (before 2.0.2: `[assembler]-Binette-[sample_id]-Refined-[Binette bin name].fa`).

</details>

Since 2.0.2 (Binette 1.4.1) the Binette log is not published; it is in the task's `.command.err`.

By default, both the raw bins (and unbinned contigs) from the actual binning methods and the binning refinement with Binette will be used for downstream bin quality control, annotation and taxonomic classification. The parameter `--postbinning_input` can be used to change this behaviour.


### Bins quality evaluation

#### QC for metagenome assembled genomes with QUAST

[QUAST](http://cab.spbu.ru/software/quast/) is a tool that evaluates genome assemblies by computing various metrics. The QUAST output is in the bin directories shown below. This QUAST output is not shown in the MultiQC report.

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/QUAST/[bin_filename]/`
  - `report.*`: QUAST report in various formats, such as html, pdf, tex, tsv, or txt
  - `transposed_report.*`: QUAST report that has been transposed into wide format (tex, tsv, or txt)
  - `quast.log`: QUAST log file
  - `metaquast.log`: MetaQUAST log file
  - `icarus.html`: Icarus main menu with links to interactive viewers
  - `icarus_viewers/contig_size_viewer.html`: Diagram of contigs that are ordered from longest to shortest
  - `basic_stats/cumulative_plot.pdf`: Shows the growth of contig lengths (contigs are ordered from largest to shortest)
  - `basic_stats/GC_content_plot.pdf`: Shows the distribution of GC content in the contigs
  - `basic_stats/[assembler]-[bin]_GC_content_plot.pdf`: Histogram of the GC percentage for the contigs
  - `basic_stats/Nx_plot.pdf`: Plot of Nx values as x varies from 0 to 100%.
  - `predicted_genes/[assembler]-[bin].rna.gff`: Contig positions for rRNA genes in gff version 3 format
  - `predicted_genes/barrnap.log`: Barrnap log file (ribosomal RNA predictor)
- `Binning/QC/`
  - `[assembler]-[binner]-[refinement]-[sample_id]-quast_summary.tsv`: QUAST output summarized per sample/condition.
  - `quast_summary.tsv`: QUAST output for all bins summarized

</details>

#### BUSCO

[BUSCO](https://busco.ezlab.org/) is a tool used to assess the completeness of a genome assembly. It is run on all the genome bins and high quality contigs obtained by the applied binning and/or binning refinement methods (depending on the `--postbinning_input` parameter).
By default, BUSCO is run in automated lineage selection mode in which it first tries to select the domain and then a more specific lineage based on phylogenetic placement.
If available, result files for the selected lineage are placed in the output directory.
If a lineage dataset is specified already with `--busco_db`, only results for this specific lineage will be generated.

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/BUSCO/[assembler]-[binner]-[sample_id]/`
  - `[sample_id]-[lineage]-busco.batch_summary.txt`: Summary table of the BUSCO results for the bins in the sample.
  - `short_summary.generic.[lineage].[assembler]-[bin].{txt,json}`: A detailed BUSCO summary for each bin, available in both plain text and JSON format.
  - `[sample_id]-[lineage]-busco.log`: Log file of the BUSCO run.
  - `[assembler]-[bin]/`
    - `prodigal_output/predicted_genes/predicted.{fna,faa}`: Predicted genes by Prodigal in FASTA format.
    - `logs/`: Logs for each of the tools used by BUSCO.
    - `run-[specific_lineage]:`
      - `full_table.tsv`: A detailed table indicating the complete BUSCO gene list for the lineage, detailing their presence in the assembly.
      - `missing_busco_list.tsv`: List of BUSCOs that were not found in the assembly.
      - `busco_sequences/*/*.{fna,faa}`: Nucleotide and aminoacid sequences of all identified BUSCOs (single copy, multi copy and fragmented).

</details>

If the parameter `busco_clean` is set to `false`, the BUSCO directory will preserve additional files, including outputs from the tools BUSCO utilizes and the `auto_lineage/` directory. This directory contains results for each lineage tested during automated lineage selection.

If the parameter `--save_busco_db` is set, additionally the used BUSCO lineage datasets are stored in the output directory.

<details markdown="1">
<summary>Output files</summary>

- `Databases/BUSCO/`
  - `busco_downloads/lineages/`: All files and lineage datasets downloaded by BUSCO when run in automated lineage selection mode. (Can currently not be used to reproduce analysis).

</details>

Besides the reference files or output files created by BUSCO, the following summary files will be generated:

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/`
  - `busco_summary.tsv`: A summary table of the BUSCO results, with % of marker genes found. If run in automated lineage selection mode, both the results for the selected domain and for the selected more specific lineage will be given, if available.

</details>

#### CheckM

[CheckM](https://ecogenomics.github.io/CheckM/) provides a set of tools for assessing the quality of genomes recovered from isolates, single cells, or metagenomes. It provides robust estimates of genome completeness and contamination by using collocated sets of genes that are ubiquitous and single-copy within a phylogenetic lineage

By default, microcosm runs CheckM with the `check_lineage` workflow that places genome bins on a reference tree to define lineage-marker sets, to check for completeness and contamination based on lineage-specific marker genes. and then subsequently runs `qa` to generate the summary files.

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/CheckM/`
  - `[assembler]-[binner]-[rawbins/Binette/DASTool]-[sample_id]_qa.txt`: Detailed statistics about bins informing completeness and contamination scores (output of `checkm qa`). This should normally be your main file to use to evaluate your results.
  - `[assembler]-[binner]-[rawbins/Binette/DASTool]-[sample_id]_lineagewf.tsv`: Overall summary file for completeness and contamination (output of `checkm lineage_wf`).
  - `[assembler]-[binner]-[rawbins/Binette/DASTool]-[sample_id]_lineagewf/`: Intermediate files for CheckM results, including CheckM generated annotations, log, lineage markers etc.
- `Binning/QC/`
  - `checkm_summary.tsv`: A summary table of the CheckM results for all bins (output of `checkm qa`).

</details>

If the parameter `--save_checkm_data` is set, additionally the used the CheckM reference datasets are stored in the output directory.

<details markdown="1">
<summary>Output files</summary>

- `Databases/CheckM/`
  - `checkm_downloads/`: All CheckM reference files downloaded from the CheckM FTP server, when not supplied by the user.
    - `checkm_data_2015_01_16/*`: a range of directories and files required for CheckM to run.

</details>

Besides the reference files or output files created by CheckM, the following summary files will be generated:

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/`
  - `checkm_summary.tsv`: A summary table of the CheckM results.

</details>

#### CheckM2

[CheckM2](https://github.com/chklovski/CheckM2) is a tool for assessing the quality of metagenome-derived genomes. It uses a machine learning approach to predict the completeness and contamination of a genome regardless of its taxonomic lineage.

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/CheckM2/`
  - `[assembler]-[binner]-[rawbins/Binette/DASTool]-[sample_id]_checkm2_report.tsv`: Detailed statistics about bins informing completeness and contamination scores. This should normally be your main file to use to evaluate your results.
  - `[assembler]-[binner]-[rawbins/Binette/DASTool]-[sample_id]/`: Intermediate files for CheckM2 results, including CheckM2 generated annotations, log, and DIAMOND alignment results.
- `Binning/QC/`
  - `checkm2_summary.tsv`: A summary table of the CheckM2 results for all bins.

</details>

If the parameter `--save_checkm2_data` is set, the CheckM2 reference datasets will be stored in the output directory.

<details markdown="1">
<summary>Output files</summary>

- `Databases/CheckM2/`
  - `checkm2_downloads/CheckM2_database/*.dmnd`: Diamond database used by CheckM2.

</details>

Besides the reference files or output files created by CheckM, the following summary files will be generated:

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/`
  - `checkm2_summary.tsv`: A summary table of the CheckM2 results.

</details>

#### GUNC

[Genome UNClutterer (GUNC)](https://grp-bork.embl-community.io/gunc/index.html) is a tool for detection of chimerism and contamination in prokaryotic genomes resulting from mis-binning of genomic contigs from unrelated lineages. It does so by applying an entropy based score on taxonomic assignment and contig location of all genes in a genome. It is generally considered as a additional complement to CheckM results.

<details markdown="1">
<summary>Output files</summary>

- `Binning/QC/gunc_summary.tsv`
- `Binning/QC/gunc_checkm_summary.tsv`
- `[gunc-database].dmnd`
- `GUNC/`
  - `raw/`
    - `[assembler]-[binner]-[refinement]-[sample_id]/[fasta input file name]/GUNC_checkM.merged.tsv`: Per sample GUNC [output](https://grp-bork.embl-community.io/gunc/output.html) containing with taxonomic and completeness QC statistics.
  - `checkmmerged/`
    - `[assembler]-[binner]-[refinement]-[sample_id]/[checkm input file name]/GUNC.progenomes_2.1.maxCSS_level.tsv`: Per sample GUNC output merged with output from [CheckM](#checkm)

</details>

If `--gunc_save_db` is specified, the output directory will also contain the requested database in DIAMOND format. `--gunc_database_type` takes GUNC's own names: `progenomes_2.1` (default), `progenomes_3`, `gtdb_95` or `gtdb_214`; the pre-2.0.2 values `progenomes` and `gtdb` are mapped to `progenomes_2.1` and `gtdb_95` with a warning.

<details markdown="1">
<summary>Output files</summary>

- `Databases/GUNC/`
  - `*.dmnd`: Diamond database used by GUNC.

</details>

#### Assembly statistics (`assembly_stats.py`)

The assembly statistics script computes per-assembly metrics used by the pipeline for QC and summary reporting. It is a small Python utility that parses one or more assembly FASTA files and calculates common assembly-level statistics such as contig counts, total assembly length, N50/L50, longest contig, GC content, and counts of contigs above configurable length thresholds. The script is intended to be invoked by Nextflow processes (e.g., `modules/local/finalize/assemblybased/assembly_stats.nf`) and the bin QC subworkflow (`subworkflows/local/bin_qc.nf`).

<details>
<summary>What it does</summary>

- Reads an assembly FASTA and computes per-assembly metrics:
  - number of contigs (optionally applying a minimum contig length filter)
  - total assembly length (sum of contig lengths)
  - N50 and L50
  - longest contig length
  - mean and median contig lengths
  - GC percentage (overall)
  - counts of contigs above common thresholds (e.g., >1 kb, >5 kb, >10 kb)
- Produces a per-assembly TSV (one row per input FASTA / sample) for programmatic consumption.
</details>


<details>
<summary>Output files</summary>

- `Binning/QC/AssemblyStats/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]-[sample_id].assembly_stats.tsv`

</details>

<details>
<summary>Columns explained</summary>

- sample_id: pipeline/sample identifier
- input_fasta: input FASTA filename
- assembler: assembler name or pipeline-provided tag (optional)
- n_contigs: number of contigs counted (respecting min_contig_length if set)
- total_length: sum of counted contig lengths (bp)
- n50: N50 length (bp)
- l50: L50 count (number of contigs reaching N50)
- longest_contig: length of the longest contig (bp)
- mean_contig_length: arithmetic mean of contig lengths (bp)
- median_contig_length: median contig length (bp)
- gc_percent: percentage of G or C bases across all counted contigs
- contigs_gt_1000bp / contigs_gt_5000bp / contigs_gt_10000bp: counts above thresholds (thresholds configurable)
- min_contig_length_used: minimum contig length used for counts (e.g., 0 or 1000)
- runtime_seconds: elapsed time for the script run
</details>

Notes and recommendations
- By default the script can count all contigs (min contig length = 0). For comparability across datasets, consider setting a minimum contig length (e.g., 1000).
- N50/L50 are computed in the conventional manner: sort contigs by descending length, compute cumulative sum, find the length where cumulative sum >= 50% of the total; L50 is the number of contigs contributing to that cumulative sum.

### Taxonomic classification of binned genomes

#### sourmash

[sourmash](https://sourmash.readthedocs.io/en/latest/) is a tool for computing and comparing MinHash sketches of DNA sequences. It is used in this pipeline for taxonomic classification of trimmed reads. This significantly expands the range of operations that can be done quickly and in low memory.

Currently, the pipeline does not automatically download the sourmash database. Users must obtain pre-built databases from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/) or build their own following the instructions [here](https://github.com/tnmquann/microcosm/wiki/Installation#2-sourmash), and provide the `--sourmash_database` and `--sourmash_ksize` parameters corresponding to the database path and its k-mer length.

<details markdown="1">
<summary>Output files</summary>

- `Taxonomy/sourmash`
  - `bins_csv/sourmash_csv_collected_mag.csv`: Path to the bins of `[sample_id]`, located in the Nextflow `/work/` cache folder. The CSV header is `name,genome_filename,protein_filename`.
  - `sketches/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]-[sample_id].batch.manysketch.zip`: Result of running `sourmash scripts manysketch`.
  - `sketches/single_sketches/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]/manysketch_output/zip_files/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]-[sample_id]_[ksize].sig.zip`: Result for `[sample_id]` and `[ksize]` extracted from `*.batch.manysketch.zip`. This profile can be adjusted via the `--sourmash_profile` parameter.
  - `fastmultigather/fastmultigather/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]-[sample_id].batch.manysketch_sourmash_gather.csv`: Result of running `sourmash fastmultigather` on `batch.batch.manysketch.zip` with the database provided in `--sourmash_database`. This file contains all raw information returned by `sourmash fastmultigather` for all `[sample_id]`.
  - `taxannotate/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]-[sample_id].batch.manysketch_sourmash_gather.with-lineages.csv.gz`: Result of running `sourmash taxannotate` on `*.batch.manysketch_sourmash_gather.csv` with the database provided in `--sourmash_taxonomy_csv`. This file contains all raw information returned by `sourmash taxannotate` for all `[sample_id]`.
  - `taxgenome/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]-[sample_id].classifications.csv`: Result of running `sourmash taxgenome` on `*.batch.manysketch_sourmash_gather.with-lineages.csv.gz`. This file contains aggregated taxonomic abundance information for all `[sample_id]`.
  - `summary/[sample_id]_combined_{sourmash_gather,sourmash_gather.with-lineages,genome_classification}.csv`: Summary files for each step: `sourmash fastmultigather`, `sourmash taxannotate`, and `sourmash taxgenome` for each `[sample_id]`.

</details>

#### GTDB-Tk

With `--bin_classifier gtdbtk --gtdbtk_db <release226>`, bins (and `--genome_input` genomes without a lineage) are classified with [GTDB-Tk](https://github.com/Ecogenomics/GTDBTk) `classify_wf` instead of sourmash, one call per sample. The summaries are converted to the same table as sourmash, so the bacterial routing works the same way.

<details markdown="1">
<summary>Output files</summary>

- `Taxonomy/GTDB-Tk/`
  - `[bin_set]/[bin_set].{bac120,ar53}.summary.tsv`: GTDB-Tk classification summaries (lineage, closest reference, ANI, `warnings`).
  - `[bin_set]/[bin_set].log`, `[bin_set].warnings.log`, `gtdbtk.json`, `classify/`: GTDB-Tk logs and intermediate files.
  - `summary/[bin_set].gtdbtk_classification.csv`, `summary/[sample_id]_combined_genome_classification.csv`: classifications in the sourmash `genome_classification` format, used for routing.

</details>

### Genome annotation of binned genomes

#### Prokka

Whole genome annotation is the process of identifying features of interest in a set of genomic DNA sequences, and labelling them with useful information. [Prokka](https://github.com/tseemann/prokka) is a software tool to annotate bacterial, archaeal and viral genomes quickly and produce standards-compliant output files.

<details markdown="1">
<summary>Output files</summary>

- `Annotation/Prokka/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]/[bin_filename].prokka`
  - `<samplename>.gff`: annotation in GFF3 format, containing both sequences and annotations
  - `<samplename>.gbk`: annotation in GenBank format, containing both sequences and annotations
  - `<samplename>.fna`: nucleotide FASTA file of the input contig sequences
  - `<samplename>.faa`: protein FASTA file of the translated CDS sequences
  - `<samplename>.ffn`: nucleotide FASTA file of all the prediction transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA)
  - `<samplename>.sqn`: an ASN1 format "Sequin" file for submission to Genbank
  - `<samplename>.fsa`: nucleotide FASTA file of the input contig sequences, used by "tbl2asn" to create the .sqn file
  - `<samplename>.tbl`: feature Table file, used by "tbl2asn" to create the .sqn file
  - `<samplename>.err`: unacceptable annotations - the NCBI discrepancy report.
  - `<samplename>.log`: contains all the output that Prokka produced during its run
  - `<samplename>.txt`: statistics relating to the annotated features found
  - `<samplename>.tsv`: tab-separated file of all features (locus_tag, ftype, len_bp, gene, EC_number, COG, product)

</details>

#### Bakta

[Bakta](https://github.com/oschwengers/bakta) is a tool for the rapid & standardised annotation of bacterial genomes and plasmids from both isolates and MAGs. It provides dbxref-rich, sORF-including and taxon-independent annotations in machine-readable JSON & bioinformatics standard file formats for automated downstream analysis. The output is used by some of the functional screening tools.

<details markdown="1">
<summary>Output files</summary>

- `Annotation/Prokka/[assembler]-[binner/binrefine]-[rawbins/Binette/DASTool]/[bin_filename].bakta/`
  - `<samplename>.gff3`: annotations & sequences in GFF3 format
  - `<samplename>.gbff`: annotations & sequences in (multi) GenBank format
  - `<samplename>.ffn`: feature nucleotide sequences as FASTA
  - `<samplename>.fna`: replicon/contig DNA sequences as FASTA
  - `<samplename>.embl`: annotations & sequences in (multi) EMBL format
  - `<samplename>.faa`: CDS/sORF amino acid sequences as FASTA
  - `<samplename>_hypothetical.faa`: further information on hypothetical protein CDS as simple human readble tab separated values
  - `<samplename>_hypothetical.tsv`: hypothetical protein CDS amino acid sequences as FASTA
  - `<samplename>.tsv`: annotations as simple human readble TSV
  - `<samplename>.txt`: summary in TXT format

</details>


If `--save_bakta_db` is specified, the output directory will also contain the requested database.

<details markdown="1">
<summary>Output files</summary>

- `Databases/Bakta/`
  - `bakta_database/`: Bakta database files used for annotation.

</details>

## Bacterial genome analysis

Bacterial bins (`--enable_bacterial_downstream`) or genome FASTAs (`--genome_input`) resolved as `d__Bacteria` are typed and screened for AMR. Each tool writes one file per genome (`[genome_id]` = bin name or `sample_id` of `--genome_input`) and one stacked summary per tool (`summary/[prefix]_[tool].tsv`, `genome_id` first). Folders of tools that did not run are absent.

### Routing

<details markdown="1">
<summary>Output files</summary>

- `Bacterial_Analysis/routing/`
  - `bacterial_routing_manifest.tsv`: genomes sent to the downstream tools, with their lineage, the matched `--bacterial_decision_table` row and the steps/parameters chosen.
  - `excluded_genomes.tsv`: genomes not analysed (non-bacterial lineage, e.g. archaea).
  - `unresolved_genomes.tsv`: genomes without a usable lineage, with the reason given by the classifier (e.g. `no_resolved_lineage_from_BIN_CLASSIFICATION (gtdbtk: No bacterial or archaeal marker)`).

</details>

### General typing

[MLST](https://github.com/tseemann/mlst), [VirulenceFinder](https://bitbucket.org/genomicepidemiology/virulencefinder) and [PlasmidFinder](https://bitbucket.org/genomicepidemiology/plasmidfinder).

<details markdown="1">
<summary>Output files</summary>

- `Bacterial_Analysis/general_typing/`
  - `mlst/[genome_id].mlst.tsv`: scheme, sequence type and alleles.
  - `virulencefinder/[genome_id].virulencefinder.{tsv,txt,json,standard.json}`, `*-virulence_genes.fsa`, `*-hit_in_genome_seq.fsa`: virulence genes found.
  - `plasmidfinder/[genome_id].plasmidfinder.{tsv,txt,json}`, `*-plasmid_seqs.fsa`, `*-hit_in_genome_seq.fsa`: plasmid replicons found.
  - `summary/[prefix]_{mlst,virulencefinder,plasmidfinder}.tsv`.

</details>

### Antimicrobial resistance

[AMRFinderPlus](https://github.com/ncbi/amr), [ABRicate](https://github.com/tseemann/abricate), [RGI](https://github.com/arpcard/rgi) (contig mode), [ResFinder](http://genepi.food.dtu.dk/resfinder) with PointFinder and DisinFinder, and [DeepARG](https://github.com/gaarangoa/deeparg). Each report is converted to one format by [hAMRonization](https://github.com/pha4ge/hAMRonization) and normalised to ARO terms by [ARGnorm](https://github.com/BigDataBiology/argNorm) (RGI is already in ARO terms).

<details markdown="1">
<summary>Output files</summary>

- `Bacterial_Analysis/amr/`
  - `amrfinderplus/[genome_id].amrfinderplus.tsv`
  - `abricate/[genome_id].abricate.tsv`
  - `rgi/[genome_id].rgi.{txt,json}`
  - `resfinder/[genome_id].resfinder.json`, `resfinder/[genome_id].resfinder/` (ResFinder, PointFinder and DisinFinder tables, `pheno_table.txt`, hit sequences)
  - `deeparg/[genome_id].deeparg.mapping.{ARG,potential.ARG}`, `*.align.daa*`
  - `hamronization/[genome_id].[tool]_hamronized.tsv`, `argnorm/[genome_id].[tool]_hamronized_argnorm.tsv`
  - `hamronization_summary/amr_summary.tsv`, `amr_summary_argnorm.tsv`: all genomes and tools in one table.
  - `summary/[prefix]_{amrfinderplus,abricate,rgi,resfinder,pointfinder,disinfinder,deeparg}.tsv`

</details>

### *Klebsiella* / *Escherichia*

[Kleborate](https://github.com/klebgenomics/Kleborate) v3 with the preset chosen from the lineage (`--kleborate_preset_map`).

<details markdown="1">
<summary>Output files</summary>

- `Bacterial_Analysis/klebsiella/`
  - `kleborate/[genome_id].kleborate.txt`
  - `summary/[prefix]_kleborate.tsv`

</details>

### *Salmonella*

[SISTR](https://github.com/phac-nml/sistr_cmd) and [SeqSero2](https://github.com/denglab/SeqSero2) for every *Salmonella*; the SISTR serovar sends Typhi to [Mykrobe](https://github.com/Mykrobe-tools/mykrobe) + [GenoTyphi](https://github.com/typhoidgenomics/genotyphi) and Paratyphi A to [Paratype](https://github.com/CHRF-Genomics/Paratype).

<details markdown="1">
<summary>Output files</summary>

- `Bacterial_Analysis/salmonella/`
  - `sistr/[genome_id].tab`, `[genome_id]-allele.{fasta,json}`, `[genome_id]-cgmlst.csv`
  - `seqsero2/[genome_id].seqsero2_result.tsv`
  - `genotyphi/[genome_id].mykrobe.json`, `[genome_id].genotype_predictResults.tsv`
  - `paratype/[genome_id].tsv`
  - `routing/[genome_id].salmonella_{routing,evidence}.tsv`: serovar route chosen and the evidence used.
  - `summary/[prefix]_{sistr,seqsero2,genotyphi,paratype,salmonella_typing}.tsv`

</details>

### Downloaded databases

Databases downloaded because no path was given are saved for later runs (turn off with `--save_<tool>_db false`):

<details markdown="1">
<summary>Output files</summary>

- `Databases/{AMRFinderPlus,RGI,ResFinder,DeepARG,VirulenceFinder,ParaType}/`

</details>

## MultiQC report

[MultiQC](https://multiqc.info/) collects the results of the run into one HTML report (`--skip_multiqc` to turn off). Sections appear only for the tools that ran: read QC (FastQC, fastp, hostile), microcosm top taxa, sylph and sylph-tax, RGI bwt, QUAST and Bowtie2 for assemblies, contigs (SeqKit + coverage, Pyrodigal or Prokka, geNomad, Tiara, skani), bins (Tiara, QUAST, assembly_stats, CheckM2, CheckM, BUSCO, GUNC, Prokka / Bakta, GTDB-Tk or sourmash, bin taxonomy and summary), bacterial genomes (overview, Kleborate, Salmonella typing, RGI main), the parameters that differ from the defaults and the software versions.

<details markdown="1">
<summary>Output files</summary>

- `MultiQC/`
  - `[prefix]_multiqc_report.html`: the report.
  - `[prefix]_multiqc_report_data/`: the parsed data behind every section.
- `pipeline_info/`
  - `microcosm_software_versions.yml`: versions of every tool used in the run.
  - Nextflow execution report, timeline and trace.

</details>
