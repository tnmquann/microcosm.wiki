# Welcome to **metaflow**

<img src="https://github.com/tnmquann/profiler_sourmash/blob/main/docs/images/metaflow_logo.png" width="40%" alt="metaflow logo"/>

**metaflow** is a robust, modular pipeline built on [Nextflow](https://www.nextflow.io/) for comprehensive analysis of Illumina **short-read** metagenomic data. Designed with practical experience in mind, this workflow streamlines both rapid, read-level classification and high-resolution genome assembly, making it accessible for users with minimal computational background. It delivers rapid, actionable results for professionals working in molecular epidemiology, enabling timely insights for outbreak investigation and surveillance, and is optimized to run efficiently on resource-limited devices for broad accessibility in laboratory and field settings.

## Key Features

- **Read-based Analysis**  
  - Taxonomic assignment for each sequencing read is performed using an optimized combination of [`sourmash`](https://github.com/sourmash-bio/sourmash) and [`YACHT`](https://github.com/KoslickiLab/YACHT). This approach ensures fast, scalable processing, even for large datasets. Reference databases can be customized to fit your specific research needs.
  - Detection of antimicrobial resistance genes (ARGs) is integrated via [`rgi_bwt`](https://github.com/arpcard/rgi/blob/master/docs/rgi_bwt.rst), providing actionable insights into resistance profiles.

- **Metagenome Assembly & Binning**  
  - The pipeline assembles contigs and performs binning to recover Metagenome Assembled Genomes (MAGs), enabling *in silico* characterization of microbial communities.

For step-by-step installation instructions, parameter explanations, and advanced usage tutorials, please refer to the sidebar navigation.
