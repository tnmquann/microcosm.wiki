<div align="center">

<img src="https://raw.githubusercontent.com/tnmquann/microcosm/main/docs/images/microcosm_logo.png" width="380" alt="microcosm"/>

### Short-read metagenomics, from reads to typed bacterial genomes

<p>
<a href="https://github.com/tnmquann/microcosm/wiki/Quick-start"><b>Quick start</b></a> ·
<a href="https://github.com/tnmquann/microcosm/wiki/microcosm-cookbook"><b>Cookbook</b></a> ·
<a href="https://github.com/tnmquann/microcosm/wiki/Parameters"><b>Parameters</b></a> ·
<a href="https://github.com/tnmquann/microcosm/wiki/Outputs"><b>Outputs</b></a> ·
<a href="https://github.com/tnmquann/microcosm/releases/tag/2.0.2"><b>Release 2.0.2</b></a>
</p>

</div>

---

**microcosm** (formerly **metaflow**) is a modular [Nextflow](https://www.nextflow.io/) pipeline for Illumina short-read shotgun metagenomes. It gives fast answers from the reads, recovers genomes from the assemblies, types the bacteria it finds and summarises everything in one report. It is made for molecular epidemiology (outbreaks, surveillance), is usable without a strong computing background, and runs on modest hardware.

> [!NOTE]
> **microcosm 2.0.2** (binning patch of 2.0.0, the first release under the new name) needs **Nextflow ≥ 26.04**. Coming from metaflow 1.x? See [Upgrading](https://github.com/tnmquann/microcosm/wiki/Troubleshooting-and-FAQ#upgrading-from-metaflow-1x).
>
> Release 2.0.2 was published again on 2026-12-20 under the same version number, with fixes for bins that were lost or mislabelled after binning. If you ran 2.0.2 before that day, run `nextflow drop tnmquann/microcosm && nextflow pull tnmquann/microcosm -r 2.0.2` once.

<table>
<tr>
<td width="50%" valign="top">

#### Read-based profiling
- **sourmash + YACHT** (default) or **sylph** (+ sylph-tax)
- AMR genes on reads with **RGI bwt**
- **phyloseq** and **taxburst** tables for downstream analysis

</td>
<td width="50%" valign="top">

#### Genome-resolved metagenomics
- **MEGAHIT / metaSPAdes**, contig analysis
- Six binners, **Binette / DAS Tool** refinement
- **CheckM2, CheckM, BUSCO, GUNC**; sourmash or **GTDB-Tk**

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Bacterial genome analysis
- MLST, VirulenceFinder, PlasmidFinder
- **AMRFinderPlus, ABRicate, RGI, ResFinder, DeepARG**
- **Kleborate**; **SISTR, SeqSero2, GenoTyphi, Paratype**
- On MAGs or on your own genome FASTA files

</td>
<td width="50%" valign="top">

#### One report per run
- **MultiQC** from read QC to typed genomes
- Every tool version in one file
- Summary of the parameters you changed

</td>
</tr>
</table>

## Where to start

| If you are... | Read |
| :--- | :--- |
| **new to microcosm** | [Quick start](https://github.com/tnmquann/microcosm/wiki/Quick-start), then the [Cookbook](https://github.com/tnmquann/microcosm/wiki/microcosm-cookbook) recipe for your goal |
| **setting up a server** | [Installation](https://github.com/tnmquann/microcosm/wiki/Installation): software and databases |
| **looking for a parameter or a file** | [Parameters](https://github.com/tnmquann/microcosm/wiki/Parameters), [Outputs](https://github.com/tnmquann/microcosm/wiki/Outputs) |
| **curious how it works** | [Overview](https://github.com/tnmquann/microcosm/wiki/Overview) |
| **stuck, or upgrading from 1.x** | [Troubleshooting & FAQ](https://github.com/tnmquann/microcosm/wiki/Troubleshooting-and-FAQ) |

The sidebar lists every page.
