# Welcome to **microcosm**

<img src="https://github.com/tnmquann/microcosm/blob/main/docs/images/microcosm_logo.png" width="40%" alt="microcosm logo"/>

**microcosm** (formerly **metaflow**) is a robust, modular pipeline built on [Nextflow](https://www.nextflow.io/) for comprehensive analysis of Illumina **short-read** metagenomic data. Designed with practical experience in mind, this workflow streamlines both rapid, read-level classification and high-resolution genome assembly, making it accessible for users with minimal computational background. It delivers rapid, actionable results for professionals working in molecular epidemiology, enabling timely insights for outbreak investigation and surveillance, and is optimized to run efficiently on resource-limited devices for broad accessibility in laboratory and field settings.

> [!NOTE]
> **microcosm 2.0.0** is the first release under the new name. It requires **Nextflow ≥ 26.04**. Processes are now named `MICROCOSM:...` and the read-based processed table is `<prefix>.processed_microcosm.csv`. See the [release notes](https://github.com/tnmquann/microcosm/releases/tag/2.0.0) for all changes.

## Key Features

- **Read-based Analysis**
  - Taxonomic assignment for each sequencing read is performed using an optimized combination of [`sourmash`](https://github.com/sourmash-bio/sourmash) and [`YACHT`](https://github.com/KoslickiLab/YACHT). This approach ensures fast, scalable processing, even for large datasets. Reference databases can be customized to fit your specific research needs.
  - [`sylph`](https://github.com/bluenote-1577/sylph) as an alternative or additional profiler (`--readbased_taxotools sylph` or `microcosm,sylph`), with optional [`sylph-tax`](https://github.com/bluenote-1577/sylph-tax) taxonomy.
  - Post-processing of the profiles into a standard table, [`phyloseq`](https://joey711.github.io/phyloseq/) tables and [`taxburst`](https://github.com/taxburst/taxburst) charts (`--readbased_postprocess`).
  - Detection of antimicrobial resistance genes (ARGs) is integrated via [`rgi_bwt`](https://github.com/arpcard/rgi/blob/master/docs/rgi_bwt.rst), providing actionable insights into resistance profiles.

- **Metagenome Assembly & Binning**
  - The pipeline assembles contigs and performs binning to recover Metagenome Assembled Genomes (MAGs), enabling *in silico* characterization of microbial communities.
  - Bin quality control, annotation and taxonomic classification with sourmash or [`GTDB-Tk`](https://github.com/Ecogenomics/GTDBTk).

- **Bacterial Genome Analysis**
  - Typing (MLST, VirulenceFinder, PlasmidFinder), AMR profiling (AMRFinderPlus, ABRicate, RGI, ResFinder/PointFinder/DisinFinder, DeepARG, harmonised with hAMRonization and ARGnorm) and species-specific typing for *Klebsiella* (Kleborate) and *Salmonella* (SISTR, SeqSero2, GenoTyphi, Paratype).
  - Runs on the bacterial bins of an assembly run (`--enable_bacterial_downstream`) or on your own genome FASTA files (`--genome_input`).

- **One MultiQC report** summarising read QC, profiles, assemblies, contigs, bins and bacterial genomes.

## Where to start

| If you are... | Read |
| :--- | :--- |
| new to microcosm | [Quick start](https://github.com/tnmquann/microcosm/wiki/Quick-start), then the [Cookbook](https://github.com/tnmquann/microcosm/wiki/microcosm-cookbook) recipe for your goal |
| setting up a server | [Installation](https://github.com/tnmquann/microcosm/wiki/Installation) (software and databases) |
| looking for a parameter or a file | [Parameters](https://github.com/tnmquann/microcosm/wiki/Parameters), [Outputs](https://github.com/tnmquann/microcosm/wiki/Outputs) |
| curious how it works | [Overview](https://github.com/tnmquann/microcosm/wiki/Overview) |
| stuck or upgrading from metaflow 1.x | [Troubleshooting & FAQ](https://github.com/tnmquann/microcosm/wiki/Troubleshooting-and-FAQ) |

The sidebar on the right lists every page.
