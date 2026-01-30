> [!IMPORTANT]
> **Database dependencies**
> - metaflow relies on `sourmash` and `YACHT` for robust taxonomic classification. 
> - If your workflow involves **read-based analysis** (requires both sourmash & YACHT) or **assembly-based analysis with taxonomic classification** (requires sourmash), you must prepare these databases prior to execution.
> - For detailed setup instructions, please refer to the [Manual Database Setup](https://github.com/tnmquann/metaflow/wiki/Installation#manual-database-setup-instructions) section.

> [!CAUTION]
> **Compatibility Warning** - To ensure seamless integration, your `sourmash` and `YACHT` databases must be generated using identical parameters: **database type** (e.g., GTDB), **k-mer size**, and **scaled value**. Mismatched parameters will cause pipeline failures.

## Read-based analysis

Once your `sourmash` and `YACHT` databases are ready, you can launch the `metaflow` pipeline. Below are examples for different input formats.

### Option 1: Using a samplesheet (CSV)
This is the recommended method for complex datasets.

```bash
nextflow run main.nf \
    --input /path/to/your/samples.csv \
    --input_format csv \
    -profile conda \
    --outdir /path/to/output/directory \
    --sourmash_database /path/to/your/sourmash_database \
    --yacht_database /path/to/your/yacht_database.json \
    --enable_readbase
```

### Option 2: Using a Directory of FASTQ files
Useful for quick runs on a folder of raw data.

```bash
nextflow run main.nf \
    --input /path/to/your/fastq_directory \
    --input_format directory \
    -profile conda \
    --outdir /path/to/output/directory \
    --sourmash_database /path/to/your/sourmash_database \
    --yacht_database /path/to/your/yacht_database.json \
    --enable_readbase
```

> [!NOTE]
> **Configuration details**
> - The examples above use the `conda` profile.
> - Default settings assume a **k-size of 31** for both databases.
> - The pipeline is configured to perform **only** read-based taxonomic classification.
> - To include read-based Antimicrobial Resistance Gene (ARG) analysis, append the `--enable_rgi_bwt` flag.

> [!TIP]
> **Database recommendation**
> For comprehensive bacterial and archaeal analysis, we recommend using the **GTDB-R226** database.
> - Use `k=31` for **species-level** resolution.
> - Use `k=51` for **strain-level** resolution.

---

## Assembly-based analysis

For assembly-based workflows, ensure your `sourmash` database is prepared.

```bash
nextflow run main.nf \
    --input /path/to/your/samples.csv \
    --input_format csv \
    -profile conda \
    --outdir /path/to/output/directory \
    --sourmash_database /path/to/your/sourmash_database
```

> [!NOTE]
> **Workflow overview**
> Running the command above (defaulting to `k=31` for sourmash) triggers a comprehensive analysis pipeline:
> 1.  **Preprocessing:** Quality control of raw sequences.
> 2.  **Assembly:** Parallel assembly using **MEGAHIT** and **metaSPAdes**.
> 3.  **QC:** Assembly quality assessment via **QUAST**.
> 4.  **Contig analysis:** Basic analysis of assembled contigs (skani is excluded).
> 5.  **Binning:** Multi-tool binning with **MetaBAT2**, **MaxBin2**, **COMEBin**, and **SemiBin2**.
> 6.  **Refinement:** Bin consolidation and refinement using **Binette**.
> 7.  **Bin QC:** Quality assessment with **CheckM2**.
> 8.  **Annotation:** Bin annotation via **Prokka**.
> 9.  **Classification:** Taxonomic classification of bins using **sourmash**.
>
> *Note: Apart from the user-provided `sourmash` database, all other required reference data will be automatically downloaded by the pipeline.*

> [!TIP]
> **Customization**
> If you prefer to perform taxonomic classification manually (e.g., using GTDB-Tk), you can disable the automated step by adding `--skip_bin_classification`.

---

## Troubleshooting & FAQ

### Why is the proportion of unclassified reads so high?

> [!NOTE]
> **Understanding Unclassified Reads**
> A high unclassified proportion (>50%) represents the estimated DNA mass in your sample that `sourmash gather` could not match to any reference genome.
>
> Accurate relative abundance estimation relies on the reference database having near-perfect coverage of the strains in your sample. In metagenomics, this is often theoretically ideal but practically difficult to achieve.

**Common causes:**

1.  **Unweighted results:**
    *   *Issue:* Calculating k-mer proportions based only on presence/absence.
    *   *Impact:* Sequencing errors generate unique k-mers that don't match references, inflating the unclassified count.

2.  **Weighted results issues:**
    *   **Strain-level bias:** If your sample contains a specific strain absent from the database (or only a distant relative is present), its DNA mass cannot be accurately assigned.
    *   **Low ANI (Average Nucleotide Identity):** Low genetic similarity between sample and reference reduces k-mer matches, underestimating the identified DNA mass (`bp_match`).
    *   **High scaled parameter ($\sigma$):** A large scaled value (e.g., 10,000) undersamples the data. Rare organisms may be missed entirely, or their abundance estimated unreliably.
    *   **Inappropriate k-mer size:** A very large $k$ (e.g., 51) makes the search highly specific but "brittle." Minor evolutionary divergences prevent k-mers from matching, reducing sensitivity.

3.  **Assembler limitations:**
    *   Low-abundance organisms may not be fully recovered during assembly.
    *   Assemblers often collapse strain variants into a single consensus, losing specific variation data.

### Error: Incompatible sourmash/YACHT database versions

If the pipeline fails due to database incompatibility, verify that your `sourmash` and `YACHT` files share the exact same attributes:
*   **Database Type:** (e.g., GTDB, RefSeq)
*   **k-mer Size:** (e.g., 31, 51)
*   **Scaled Value:** (e.g., 1000, 2000)

*Solution:* You must regenerate the databases with matching parameters or download compatible pre-computed versions.

### How is Relative Abundance calculated?

In the read-based sub-workflow, relative abundance is computed in `${projectDir}/bin/py_scripts/read_based/process_sourmash_results.py` using the formula:

$$ \boxed{\text{relative\\_abundance} = \left(\frac{\text{unique\\_intersect\\_bp}}{\text{scaled}} \times \text{median\\_abund}\right) \times \frac{1}{\text{total\\_weighted\\_hashes}}} $$

<details markdown="1">
<summary><strong>Why use <code>median_abund</code> instead of <code>mean_abund</code>?</strong></summary>

We use `median_abund` because it is robust against outliers. In complex metagenomes, coverage depth can vary wildly across a genome due to sequencing bias or conserved regions. The median provides a more stable representation of the "typical" abundance of a species than the mean.

</details>

### `Max. contig ID length` error when annotating MAGs with Prokka
[This issue](https://github.com/tseemann/prokka/issues/76) typically shows up when Prokka is given assemblies with very long contig identifiers, which is common for MAGs produced by metaSPAdes.
* Option 1 (recommended): Add `--annotation_prokka_retaincontigheaders` so Prokka keeps the original contig names instead of trying to rewrite them. This is the safest fix and works well in most pipelines.
* Option 2 (generally not preferred): Switch the assembler from metaSPAdes to MEGAHIT. metaSPAdes tends to generate extremely long contig IDs, which is what usually triggers this error.
* Option 3: Use Bakta for annotation (`--bin_annotation_tool bakta`), or skip the bin annotation step entirely with `--skip_bin_annotation` and run annotation manually later if you need more con

### Reporting other issues

If you encounter an error not covered here, please reach out via the GitHub repository issues page or contact us at `quantnm@oucru.org` or `minhquan.tdn.ct1619@gmail.com`. To help us debug effectively, please include:

*   **Versions:** metaflow and Nextflow versions.
*   **Environment:** Operating System (OS).
*   **Error Log:** The complete error message from the terminal and any relevant `.log` files.
*   **Context:** The exact command run (including parameters) and steps taken prior to failure.
*   **Data:** A description of the input data (or a sample file, if shareable).

We are committed to resolving your issues promptly!