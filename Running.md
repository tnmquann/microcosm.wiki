## Quick Start <a name="Quick-Start"></a>

```bash
# With csv file
nextflow run main.nf \
    --input /path/to/your/samples.csv \
    --input_format csv \
    -profile conda \
    --outdir /path/to/output/directory \
    --hostile_reference /path/to/hostile/reference \
    --hostile_index "your-hostile-index-name" \
    --hostile_ref_name "your-hostile-ref-name" \
    --sourmash_database /path/to/your/sourmash_database \
    --yacht_database /path/to/your/yacht_database.json \
    --ksize 31

# With directory of FASTQ files
nextflow run main.nf \
    --input /path/to/your/fastq_directory \
    --input_format directory \
    -profile conda \
    --outdir /path/to/output/directory \
    --hostile_reference /path/to/hostile/reference \
    --hostile_index "your-hostile-index-name" \
    --hostile_ref_name "your-hostile-ref-name" \
    --sourmash_database /path/to/your/sourmash_database \
    --yacht_database /path/to/your/yacht_database.json \
    --ksize 31
```

---

## Input Requirements <a name="Input-Requirements"></a>

### Sample CSV Format
The input file (e.g. 'input.csv') is a six-column, comma-separated file with the following structure:
```csv
sample_id,run_id,group,short_reads_1,short_reads_2,long_reads
sample1,1,0,data/sample1_1.fq.gz,data/sample1_2.fq.gz,data/sample1.fastq.gz
```
-   **`sample_id`**: Sample identifier, which determines the subdirectory where results are stored per-sample.
-   **`run_id`**: Run identifier, which determines the highest-level directory name in the results directory.
-   **`group`**: Group ID, which can be any string.
-   **`short_reads_1`**: Location of input forward read FASTQ files.
-   **`short_reads_2`**: Location of input reverse read FASTQ files.
-   **`long_reads`**: Location of input long read FASTQ files.

> ℹ️ **Input File Formatting**
> - Any number of samples can be included, provided they do not have identical `run_id` and `sample_id` combinations.
> - Inputs containing spaces should be enclosed in quotation marks (`"`).
> - Periods (`.`) in sample and run IDs will be automatically replaced with underscores (`_`) in the output.

### Directory Format
A directory containing paired-end FASTQ files. The pipeline automatically identifies read pairs based on common naming conventions (`_1`/`_2`).

### Supported File Formats
-   **Short reads**: `.fastq.gz`, `.fastq`
-   **Long reads**: `.fasta`, `.fa`

---

## Pipeline Parameters <a name="Pipeline-Parameters"></a>

### Required Parameters

| Parameter           | Description                               | Default Value |
| ------------------- | ----------------------------------------- | ------------- |
| `input`             | Path to input CSV file or FASTQ directory | `null`        |
| `input_format`      | Input format (`csv` or `directory`)       | `csv`         |
| `sourmash_database` | Path to sourmash SBT database             | `null`        |
| `yacht_database`    | Path to YACHT database JSON file          | `null`        |

### Preprocessing Parameters

| Parameter             | Description                                                        | Default Value     |
| --------------------- | ------------------------------------------------------------------ | ----------------- |
| `hostile_reference`   | Path to a pre-existing hostile reference directory. If `null`, it will be downloaded. | `null`            |
| `hostile_index`       | Name of the hostile index to use or download.                      | `"human-t2t-hla"` |
| `hostile_ref_name`    | Explicit reference name for hostile.                               | `"human-t2t-hla"` |
| `fastp_adapter_fasta` | Path to a FASTA file containing adapter sequences for fastp.       | `null`            |

### Directory Configuration

| Parameter               | Description                               | Default Value                               |
| ----------------------- | ----------------------------------------- | ------------------------------------------- |
| `outdir`                | Main output directory                     | `./results`                                 |
| `merged_seq_dir`        | Directory for merged sequences            | `${params.outdir}/Merged sequences`         |
| `sketches_dir`          | Directory for sourmash sketch files       | `${params.outdir}/Sourmash - YACHT/sketches`|
| `yacht_results_dir`     | Directory for YACHT results               | `${params.outdir}/Sourmash - YACHT`         |
| `fastmultigather_dir`   | Directory for fastmultigather results     | `${params.outdir}/Sourmash - YACHT`         |
| `processed_results_dir` | Directory for final processed results     | `${params.outdir}/Sourmash - YACHT`         |
| `qc_raw_dir`            | Directory for raw read QC reports         | `${params.outdir}/QC/Raw_reads`             |
| `qc_trim_dir`           | Directory for trimmed read QC reports     | `${params.outdir}/QC/Trimming`              |
| `qc_rmhost_dir`         | Directory for host-removed QC reports     | `${params.outdir}/QC/Remove host genome`    |
| `trim_dir`              | Directory for trimmed reads               | `${params.outdir}/Trimming`                 |
| `rmhost_dir`            | Directory for host-removed reads          | `${params.outdir}/Remove host genome`       |

### Analysis Parameters

| Parameter | Description             | Default Value |
| --------- | ----------------------- | ------------- |
| `ksize`   | K-mer size for sourmash | `31`          |

### Process Control

| Parameter               | Description                      | Default Value |
| ----------------------- | -------------------------------- | ------------- |
| `enable_copymergedseqs` | Copy merged sequence files       | `true`        |
| `enable_copysketch`     | Copy sketch files                | `true`        |
| `enable_copyintermediate` | Copy intermediate files          | `true`        |
| `publish_dir_mode`      | Mode for publishing output files | `copy`        |

### Customizing Tool Arguments
For fine-grained control over the arguments passed to specific tools, define them in a Nextflow configuration file. Use the `process` scope, the `withName` selector, and the `ext` map to pass custom arguments.

For example, create a custom configuration file and supply it to the run command:
```bash
nextflow run main.nf \
    --input samples.csv \
    -profile conda \
    -c /path/to/your/custom_params.config
```

---

## Resource Requirements <a name="Resource-Requirements"></a>

The table below outlines the default computational resources for each process, identified by different process labels. These resources will automatically increase if a task is retried due to an error.

| Process Label | CPU | Memory | Time |
| --- | --- | --- | --- |
| **Default** | 1 | 7 GB | 4 hours |
| `process_single` | 1 | 6 GB | 4 hours |
| `process_low` | 4 | 12 GB | 4 hours |
| `process_medium` | 12 | 60 GB | 8 hours |
| `process_high` | 25 | 120 GB | 16 hours |
| `process_long` | (Default) | (Default) | 20 hours |
| `process_high_memory` | (Default) | 200 GB | (Default) |

If you are finding that you are running out of memory, or if you have limited swap memory, you can alter the preset resource usages for individual processes in `conf/base.config`.

---

## Error Handling <a name="Error-Handling"></a>

The pipeline implements automatic error recovery:

-   Maximum 3 retries per task
-   Automatic resource scaling on retry
-   Configurable error strategy
