## Dependencies <a name="Dependencies"></a>

### Software
- [Nextflow](https://www.nextflow.io/docs/latest/install.html) (version 24 or later recommended)
- [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (version 16 to 22, required by Nextflow)
- [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) and/or [Mamba](https://github.com/conda-forge/miniforge) for package and environment management.
- A container runtime engine like [Docker](https://www.docker.com/) or [Apptainer](https://apptainer.org/docs/admin/main/installation.html) (support is under active development).

### Hardware
- A POSIX-compatible operating system (e.g., Linux, macOS) or Windows with [WSL](https://learn.microsoft.com/en-us/windows/wsl/).
- At least 32 GB of RAM for MEGAHIT, or 128 GB if using metaSPAdes for assembly.
- At least 256 GB of disk space.
  > ℹ️ **Storage Estimates** (based on shallow shotgun metagenomics):
  > - Pipeline installation: ~100 MB
  > - Default databases: ~120 GB
  > - Intermediate/cache files: 20–50 GB (varies with sample size and quality)
  > - Output per sample: ~9 GB

### Databases
- **Read-based taxonomy**: At least one of **GTDB** or **sylph** is required. Internal testing shows GTDB R220 or RS226 perform best.
- **Contig classification**: **geNomad** and **skani** databases are required.

---

## Installation <a name="Pipeline"></a>

### 1) Get the pipeline
Clone the repository using Git:
```bash
git clone --single-branch --branch #devmodule1-hostile https://github.com/tnmquann/profiler_sourmash.git
```

Alternatively, download the [latest beta release](https://github.com/tnmquann/profiler_sourmash/archive/refs/tags/beta.zip).

### 2) Install Nextflow

**a)** Verify that Java 11 or later is installed:
```bash
java -version
```
*If Java is not installed, follow the instructions [here](https://www.nextflow.io/docs/latest/install.html).*

**b)** Download the Nextflow executable:
```bash
curl -s https://get.nextflow.io | bash
chmod +x nextflow
```

**c)** (Optional) Move the executable to a directory in your system's `$PATH`:
```bash
sudo mv nextflow /usr/local/bin
```

**d)** Test the installation:
```bash
nextflow info
```

### 3) Install Mamba and/or Conda

#### Option A: Mamba (Recommended)
Install `mamba` via [Miniforge](https://github.com/conda-forge/miniforge).

#### Option B: Conda
Installation instructions are available [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html).

### 4) Install a Container Runtime

#### Option A: Singularity
Installation instructions can be found [here](https://docs.sylabs.io/guides/3.0/user-guide/installation.html).

#### Option B: Apptainer
Installation instructions can be found [here](https://apptainer.org/docs/admin/main/installation.html).

---

## Database Preparation

### 1. Hostile

-   **Auto-download** (Default: `human-t2t-hla`): The pipeline can download the database automatically, but it will not be reusable across different runs.
-   **Manual build**:
    -   Build a `bowtie2` index from your reference sequences:
        ```bash
        bowtie2-build path/to/sequences.fa ./<db-folder>/<index-name> --threads ${threads}
        ```
    -   Human genome references are available [here](https://objectstorage.uk-london-1.oraclecloud.com/n/lrbvkel2wjot/b/human-genome-bucket/o/). Download using `wget`:
        ```bash
        wget https://objectstorage.uk-london-1.oraclecloud.com/n/lrbvkel2wjot/b/human-genome-bucket/o/{object_name}
        ```

### 2. PhiX reference
Download the PhiX genome, which is commonly used for sequencing quality control.
```bash
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/genbank/viral/Enterobacteria_phage_phiX174_sensu_lato/all_assembly_versions/GCA_002596845.1_ASM259684v1/GCA_002596845.1_ASM259684v1_genomic.fna.gz
```

### 3. sourmash

-   **Option 1**: Use pre-built databases from [ctbrown’s farm](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/):
    -   [GTDB-RS226](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/gtdb-rs226/)
    -   [GenBank (04/2025)](https://farm.cse.ucdavis.edu/~ctbrown/sourmash-db/genbank-2025.04/)
-   **Option 2**: Build your own database.
    ```bash
    # Create sketches from FASTA files
    sourmash sketch dna *.fa -o xyz.zip
    # Index sketches into a RocksDB database (recommended)
    sourmash scripts index xyz.zip -o xyz.rocksdb -c ${threads} -k ${ksize}
    # Verify the database
    sourmash scripts check xyz.rocksdb
    ```
> **Notes**
> - The "genomic representatives" version of GTDB-R220 or RS226 is recommended for best performance.
> - Use `k=31` for species-level resolution (recommended) and `k=51` for strain-level resolution.

### 4. YACHT

-   **Option 1**: Download pre-built databases from [Zenodo](https://zenodo.org/communities/yacht/records?q=&l=list&p=1&s=10&sort=newest).
    -   A direct link to the pretrained GTDB-RS226 database (ANI threshold 0.995) is available [here](https://oucruaap-my.sharepoint.com/:f:/g/personal/quantnm_oucru_org/Eu87eLI5JThKg4fNcJEYXAkBUMOSsJB3_MHtNukqVs4oag?e=4tlG0b).
-   **Option 2**: Build a custom database by following the [YACHT documentation](https://github.com/KoslickiLab/YACHT#creating-sketches-of-your-reference-database-genomes-yacht-sketch-ref).
> **Note**: An ANI threshold of 0.995 is recommended to reduce false positives, as suggested in [this article](https://doi.org/10.1093/bioinformatics/btae047).

### 5. sylph

-   **Option 1**: Use pre-built databases available on the [sylph wiki](https://github.com/bluenote-1577/sylph/wiki/Pre%E2%80%90built-databases).
-   **Option 2**: Build a custom database by following the [sylph cookbook](https://github.com/bluenote-1577/sylph/wiki/sylph-cookbook#database-sketching-options).