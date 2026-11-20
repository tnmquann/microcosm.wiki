### Table of Contents
- [Table of Contents](#table-of-contents)
- [Input Specifications ](#input-specifications-)
  - [Samplesheet CSV Input ](#samplesheet-csv-input-)
  - [Directory Input ](#directory-input-)
  - [Genome Input ](#genome-input-)
- [Running the pipeline ](#running-the-pipeline-)
- [Updating the pipeline ](#updating-the-pipeline-)
- [Version Control ](#version-control-)
- [Reproducibility ](#reproducibility-)
- [Nextflow arguments ](#nextflow-arguments-)
  - [`-profile`](#-profile)
  - [`-resume`](#-resume)
  - [`-c`](#-c)
- [Resource Requests ](#resource-requests-)
- [Custom containers \& tool arguments ](#custom-containers--tool-arguments-)
- [nf-core/configs ](#nf-coreconfigs-)
- [Background execution ](#background-execution-)
- [Memory requirements ](#memory-requirements-)
- [Bin refinement notes ](#bin-refinement-notes-)
  - [DASTool](#dastool)
  - [Binette](#binette)
- [Output Directory Structure ](#output-directory-structure-)
  - [Read-based subworkflow](#read-based-subworkflow)
  - [Assembly-based subworkflow](#assembly-based-subworkflow)
  - [Bacterial genome analysis](#bacterial-genome-analysis)
---

### Input Specifications <a name="input-specifications"></a>
**microcosm** supports two main read input formats via the `--input_format` parameter: `directory` and `csv`. Genome FASTA files for the bacterial genome analysis are given separately with `--genome_input` ([see below](#genome-input-)).

#### Samplesheet CSV Input <a name="samplesheet-csv-input"></a>

You can specify a CSV samplesheet containing paths to your FASTQ files and optional metadata. Run merging occurs after short read QC (adapter clipping, host removal, etc.), and before taxonomic profiling and assembly.

A valid samplesheet can contain the following columns:

`sample_id,run_id,group,short_reads_1,short_reads_2,long_reads`

Example available at `/test_data/sample_e2e.csv`.

**Requirements:**
- Minimum 5 comma-separated columns
- File extension: `.csv`
- Must contain header: `sample_id,group,short_reads_1,short_reads_2,long_reads` (`run_id` is optional)
- Run IDs must be unique within a multi-run sample; samples with multiple runs are automatically concatenated
- Recommended: FastQ files should be compressed (`.fastq.gz`, `.fq.gz`)
- Only single-end or paired-end short reads per samplesheet
- For single-end reads, specify `--single_end` and provide reads in `short_reads_1`

**Example command:**
```bash
nextflow run main.nf \
    --input /path/to/your/samples.csv \
    --input_format csv
```
#### Directory Input <a name="directory-input"></a>

This format currently supports only paired-end reads. Supported file patterns: `*_{1,2}*.{fastq,fastq.gz,fq,fq.gz}`.

**Example command:**
```bash
nextflow run main.nf \
    --input /path/to/your/fastq_directory \
    --input_format directory
```

#### Genome Input <a name="genome-input"></a>

`--genome_input` takes a CSV of genome FASTA files (assemblies or MAGs made elsewhere) and runs only the [bacterial genome analysis](https://github.com/tnmquann/microcosm/wiki/microcosm-cookbook#bacterial-genome-analysis): read preprocessing, assembly and binning are skipped, and `--input` is not needed.

| Column | Required | Description |
| :--- | :--- | :--- |
| `sample_id` | Yes | Genome name, used in the output file names. |
| `fasta` | Yes | Path to the FASTA file (`.fa`, `.fasta`, `.fna`, optionally `.gz`). A relative path is resolved against the folder of the CSV file. |
| `lineage` | No | GTDB lineage (`d__Bacteria;p__...;s__...`). When valid, the genome is not reclassified; when blank, it is classified with sourmash (`--sourmash_database`, `--sourmash_taxonomy_csv`) or GTDB-Tk (`--bin_classifier gtdbtk --gtdbtk_db`). |
| `run_id`, `group`, `assembler` | No | Kept as metadata. |

```csv
sample_id,fasta,lineage
kpneumoniae_HS11286,genomes/kpneumoniae_HS11286.fasta.gz,
styphi_CT18,genomes/styphi_CT18.fasta.gz,d__Bacteria;p__Pseudomonadota;c__Gammaproteobacteria;o__Enterobacterales;f__Enterobacteriaceae;g__Salmonella;s__Salmonella enterica
```

Only genomes resolved as `d__Bacteria` are analysed; the others are listed in `Bacterial_Analysis/routing/excluded_genomes.tsv` or `unresolved_genomes.tsv` with the reason. A ready-to-use example is in `test_data/bacterial_genomes/genome_input.csv`.

---

### Running the pipeline <a name="running-the-pipeline"></a>

For read-based sub-workflow, the typical command for running the pipeline is as follows:

```bash
nextflow run main.nf \ 
--input /path/to/your/samples.csv \ 
--input_format csv\ 
-profile conda \ 
--outdir /path/to/output/directory \ 
--sourmash_database /path/to/your/sourmash_database \ 
--yacht_database /path/to/your/yacht_database.json \ 
--sourmash_ksize 31
```

For assembly-based sub-workflow, the typical command for running the pipeline is as follows:

```bash
nextflow run main.nf \ 
--input /path/to/your/samples.csv \ 
--input_format csv \ 
-profile conda \ 
--outdir /path/to/output/directory \
```

This will launch the pipeline with the `conda` configuration profile. See below for more information about profiles.

Note that the pipeline will create the following files in your working directory:

```
work # Directory containing the nextflow working files
<OUTDIR> # Finished results in specified location (defined with --outdir)
.nextflow_log # Log files from Nextflow
# Other nextflow hidden files, eg. history of pipeline runs and old logs.
```

If you wish to repeatedly use the same parameters for multiple runs, rather than specifying each flag in the command, you can specify these in a params file.

Pipeline settings can be provided in a `yaml` or `json` file via `-params-file <file>`.

Do not use `-c <file>` to specify parameters as this will result in errors. Custom config files specified with `-c` must only be used for [tuning process resource specifications](https://nf-co.re/docs/usage/configuration#tuning-workflow-resources), other infrastructural tweaks (such as output directories), or module arguments (args).

The above pipeline run specified with a params file in yaml format:

```bash
nextflow run main.nf -profile conda -params-file params.yaml
```

with:

```params.yaml
input: './samplesheet.csv'
input_format: 'csv'
outdir: './results/'
<...>
```

You can also generate such `YAML`/`JSON` files via [nf-core/launch](https://nf-co.re/launch).

---

### Updating the pipeline <a name="updating-the-pipeline"></a>

When you run the above command, Nextflow automatically pulls the pipeline code from GitHub and stores it as a cached version. When running the pipeline after this, it will always use the cached version if available - even if the pipeline has been updated since. To make sure that you’re running the latest version of the pipeline, make sure that you regularly update the cached version of the pipeline:
```bash
nextflow pull tnmquann/microcosm
```

---

### Version Control <a name="version-control"></a>

Specify the pipeline version with `-r` to ensure reproducibility:
```bash
nextflow run tnmquann/microcosm -r 2.0.0
```
Find available versions on the [releases page](https://github.com/tnmquann/microcosm/releases).

---

### Reproducibility <a name="reproducibility"></a>

- Use parameter files for consistent runs.
- Do not include cluster-specific paths or institutional profiles if sharing.
- For reproducible assembly results, use `--spades_fix_cpus` or `--spadeshybrid_fix_cpus` for SPAdes, and `--megahit_fix_cpu_1` for MEGAHIT.
- MetaBAT2 uses a fixed seed by default.
- For BUSCO, download required lineage datasets in advance and specify with `--busco_db` for reproducible results.

---

### Nextflow arguments <a name="nextflow-arguments"></a>

#### `-profile`
Use this parameter to choose a configuration profile. Profiles can give configuration presets for different compute environments.

Several generic profiles are bundled with the pipeline which instruct the pipeline to use software packaged using different methods (Docker, Singularity, Podman, Shifter, Charliecloud, Apptainer, Conda) - see below.

The pipeline also dynamically loads configurations from [https://github.com/nf-core/configs](https://github.com/nf-core/configs) when it runs, making multiple config profiles for various institutional clusters available at run time. For more information and to check if your system is supported, please see the [nf-core/configs documentation](https://github.com/nf-core/configs#documentation).

Note that multiple profiles can be loaded, for example: `-profile test,docker` - the order of arguments is important! They are loaded in sequence, so later profiles can overwrite earlier profiles.

If `-profile` is not specified, the pipeline will run locally and expect all software to be installed and available on the `PATH`. This is *not* recommended, since it can lead to different results on different machines dependent on the computer environment.

- `test`
  - A profile with a complete configuration for automated testing
  - Includes links to test data so needs no other parameters
- `docker`
  - A generic configuration profile to be used with [Docker](https://docker.com/)
- `singularity`
  - A generic configuration profile to be used with [Singularity](https://sylabs.io/docs/)
- `apptainer`
  - A generic configuration profile to be used with [Apptainer](https://apptainer.org/)
- `wave`
  - A generic configuration profile to enable [Wave](https://seqera.io/wave/) containers. Use together with one of the above (requires Nextflow `24.03.0-edge` or later).
- `conda`
  - A generic configuration profile to be used with [Conda](https://conda.io/docs/). Please only use Conda as a last resort i.e. when it’s not possible to run the pipeline with Docker, Singularity, Podman, Shifter, Charliecloud, or Apptainer.

#### `-resume`
Specify this when restarting a pipeline. Nextflow will use cached results from any pipeline steps where the inputs are the same, continuing from where it got to previously. For input to be considered the same, not only the names must be identical but the files’ contents as well. For more info about this parameter, see [this blog post](https://www.nextflow.io/blog/2019/demystifying-nextflow-resume.html).

You can also supply a run name to resume a specific run: `-resume [run-name]`. Use the `nextflow log` command to show previous run names.

#### `-c`
Specify the path to a specific config file (this is a core Nextflow command). See the [nf-core website documentation](https://nf-co.re/usage/configuration) for more information.

---

### Resource Requests <a name="resource-requests"></a>

Default resource settings per process label:

| Label               | CPU | Memory | Time     |
|---------------------|-----|--------|----------|
| Default             | 1   | 16 GB  | 8 hours  |
| process_single      | 1   | 6 GB   | 4 hours  |
| process_low         | 4   | 12 GB  | 4 hours  |
| process_medium      | 12  | 60 GB  | 16 hours |
| process_high        | 25  | 120 GB | 24 hours |
| process_long        | —   | —      | 72 hours |
| process_high_memory | —   | 256 GB | —        |

For most of the pipeline steps, if the job exits with any of the error codes specified [here](https://github.com/nf-core/rnaseq/blob/4c27ef5610c87db00c3c5a3eed10b1d161abf575/conf/base.config#L18) it will automatically be resubmitted with higher resources request (2 x original, then 3 x original). If it still fails after the third attempt then the pipeline execution is stopped.

All requests are capped by `--max_cpus`, `--max_memory` and `--max_time` (Nextflow `process.resourceLimits`). To change the resource requests, please see the [max resources](https://nf-co.re/docs/usage/configuration#max-resources) and [tuning workflow resources](https://nf-co.re/docs/usage/configuration#tuning-workflow-resources) section of the nf-core website.

---

### Custom containers & tool arguments <a name="custom-containers--tool-arguments"></a>

Override containers or conda environments for specific tools using the `process` scope and `withName` selector in a custom config file.

**Example:**
```groovy
process {
    withName: TOOL_NAME {
        container = 'quay.io/biocontainers/tool:version'
    }
}
```
Pass the config file with `-c /path/to/custom.config`.
Please see the [updating tool versions](https://nf-co.re/docs/usage/configuration#updating-tool-versions) section of the nf-core website for more information.

---

### nf-core/configs <a name="nf-coreconfigs"></a>

In most cases, you will only need to create a custom config as a one-off but if you and others within your organisation are likely to be running nf-core pipelines regularly and need to use the same settings regularly it may be a good idea to request that your custom config file is uploaded to the `nf-core/configs` git repository. Before you do this please can you test that the config file works with your pipeline of choice using the `-c` parameter. For institutional or shared configs, request addition to the [nf-core/configs](https://github.com/nf-core/configs) repository.

See the main [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html) for more information about creating your own configuration files.

---

### Background execution <a name="background-execution"></a>

Nextflow handles job submissions and supervises the running jobs. The Nextflow process must run until the pipeline is finished. You can run Nextflow in the background with `-bg`, or use `screen`/`tmux` for detached sessions.

---

### Memory requirements <a name="nextflow-memory-requirements"></a>

In some cases, the Nextflow Java virtual machines can start to request a large amount of memory. We recommend adding the following line to your environment to limit this (typically in `~/.bashrc` or `~/.bash_profile`):
```bash
NXF_OPTS='-Xms1g -Xmx4g'
```

---

### Bin refinement notes <a name="bin-refinement-notes"></a>

#### DASTool

DAS Tool may not always be able to refine bins due to insufficient recovery of enough single-copy genes. In these cases you will get a NOTE such as

```bash
[16/d330a6] NOTE: Process MICROCOSM:BINNING_REFINEMENT:DASTOOL_DASTOOL (test_minigut_sample2)
```

In this case, bin refinement has not necessarily failed but was unable to complete the refinement. You will therefore not expect to find any output files in the `Binning/DASTool/` results directory for that particular sample.

If you are regularly getting such errors, you can try reducing the `--refine_bins_dastool_threshold` value, which will modify the scoring threshold defined in the [DAS Tool publication](https://www.nature.com/articles/s41564-018-0171-1).

#### Binette

Binette requires CheckM2 database to proceed. When using this tool, you need to provide the additional parameter `--checkm2_db`.

Binette may not always be able to refine bins due to insufficient recovery of enough single-copy genes. In these cases you will get a NOTE such as

```bash
[16/d330a6] NOTE: Process MICROCOSM:BINNING_REFINEMENT:BINETTE_BINETTE (test_minigut_sample2)
```

In this case, bin refinement has not necessarily failed but was unable to complete the refinement. You will therefore not expect to find any output files in the `Binning/Binette/` results directory for that particular sample.

If you are regularly getting such errors, you can try reducing the `--refine_bins_binette_min_completeness` or`--refine_bins_binette_contamination_weight`value.

---

### Output Directory Structure <a name="output-directory-structure"></a>

#### Read-based subworkflow
The following tree illustrates the organization of output files generated by the read-based subworkflow:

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

Each directory is created automatically by the pipeline and contains outputs relevant to its analysis step. The results of the ARG read-based analysis will be located in the folder `./Readbased_Analysis/rgi_bwt/`, the sourmash + YACHT profiles in `./Readbased_Analysis/Sourmash-YACHT/final_results/`, the sylph profiles in `./Readbased_Analysis/sylph/` and the post-processed tables in `./Readbased_Analysis/Post_processing/`.

#### Assembly-based subworkflow

The following tree illustrates the organization of output files generated by the assembly-based subworkflow:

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
│   │   └── QC/
│   └── SPAdes/
│       └── QC/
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
│   ├── skani/
│   └── mapped_reads/
├── Taxonomy/
│   ├── sourmash/
│   ├── GTDB-Tk/         (--bin_classifier gtdbtk)
│   └── Tiara/
├── Bacterial_Analysis/  (--genome_input or --enable_bacterial_downstream; see above)
├── MultiQC/
└── pipeline_info/
```

#### Bacterial genome analysis

With `--genome_input` or `--enable_bacterial_downstream`, results are published below `${outdir}/Bacterial_Analysis/`, one folder per tool and one file per genome (`<genome_id>.<tool>.*`), plus one summary table per tool (`<prefix>` is the last folder name of `--outdir`):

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

Every run also writes `MultiQC/<prefix>_multiqc_report.html` and `pipeline_info/` (execution report, timeline, `microcosm_software_versions.yml`).

This structure helps organize results from each major analysis step, including assembly, binning, annotation, and quality control.
