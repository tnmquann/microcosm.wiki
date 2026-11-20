## Table of Contents
- [Table of Contents](#table-of-contents)
- [Workflow Diagram ](#workflow-diagram-)
- [Pipeline Description ](#pipeline-description-)

---

## Workflow Diagram <a name="workflow-diagram"></a>

The diagram below summarizes the workflow of **microcosm** 2.0.0. Modules still planned are listed in the [Roadmap](https://github.com/tnmquann/microcosm/wiki/Roadmap).

<p align="center">
  <img src="https://github.com/tnmquann/microcosm/blob/main/docs/images/microcosm_currentbeta_cleaned_metromap_light.png" width="70%" alt="microcosm workflow diagram"/>
</p>

---

## Pipeline Description <a name="pipeline-description"></a>
**microcosm** is a modular Nextflow pipeline for comprehensive, end-to-end analysis of Illumina short-read metagenomic data. It is designed to be accessible for users with limited computational background, while providing rapid, actionable results for molecular epidemiology and related fields. The pipeline is optimized to run efficiently on resource-limited devices.

The workflow consists of nine major stages:

1. **Read Decontamination & Quality Control**
   - Pre-QC assessment with [`FastQC`](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
   - Adapter and quality trimming via [`fastp`](https://github.com/OpenGene/fastp)
   - Host-read removal using [`hostile`](https://github.com/bede/hostile)
   - PhiX removal with [`bowtie2`](https://github.com/BenLangmead/bowtie2) *(planned for future release)*
   - Depth normalization with [`BBNorm`](https://sourceforge.net/projects/bbmap/) *(planned for future release)*

2. **Read-based Analysis**
   - Taxonomic classification using [`sourmash`](https://github.com/sourmash-bio/sourmash) + [`YACHT`](https://github.com/KoslickiLab/YACHT) (`microcosm` profiler, default), [`sylph`](https://github.com/bluenote-1577/sylph) (+ optional [`sylph-tax`](https://github.com/bluenote-1577/sylph-tax)), or both (`--readbased_taxotools`)
   - Optional post-processing into a standard table, [`phyloseq`](https://joey711.github.io/phyloseq/) tables and `taxburst` charts (`--readbased_postprocess`)
   - Antimicrobial resistance gene (ARG) profiling with [`rgi_bwt`](https://github.com/arpcard/rgi/blob/master/docs/rgi_bwt.rst)

3. **De novo Assembly, Contig Evaluation & Annotation**
   - Metagenome assembly with [`MEGAHIT`](https://github.com/voutcn/megahit) or [`metaSPAdes`](https://github.com/ablab/spades)
   - Quality metrics via [`metaQUAST`](https://github.com/ablab/quast)
   - Contig evaluation & annotation:
     - Domain classification using [`Tiara`](https://github.com/ibe-uw/tiara)
     - Gene prediction with [`Pyrodigal`](https://github.com/althonos/pyrodigal) or [`Prokka`](https://github.com/tseemann/prokka)
     - Mobile genetic element detection by [`geNomad`](https://github.com/apcamargo/genomad)
     - Contigs taxonomy via [`skani`](https://github.com/bluenote-1577/skani)
     - Sequence metrics (length, GC) with [`seqkit`](https://github.com/shenwei356/seqkit)
     - Coverage calculation using [`samtools`](https://github.com/samtools/samtools)
   - Read mapping to the assemblies with [`bowtie2`](https://github.com/BenLangmead/bowtie2) (default) or [`bwa-mem2`](https://github.com/bwa-mem2/bwa-mem2) (`--binprepare_mappertool`), done **once**: the same BAM gives contig coverage and binning depths

4. **Assembly Binning & Refinement**
   - Initial binning with [`SemiBin2`](https://github.com/BigDataBiology/SemiBin), [`MaxBin2`](https://kbase.us/applist/apps/kb_maxbin/run_maxbin2/release), [`MetaBAT2`](https://pmc.ncbi.nlm.nih.gov/articles/PMC6662567/), [`COMEBin`](https://github.com/ziyewang/COMEBin), [`VAMB`](https://github.com/RasmussenLab/vamb), or [`CONCOCT`](https://github.com/BinPro/CONCOCT)
   - Refinement via [`Binette`](https://github.com/genotoul-bioinfo/Binette) or [`DAS Tool`](https://github.com/cmks/DAS_Tool)

5. **Bin Quality Evaluation**
   - Completeness/contamination checks with [`BUSCO`](https://busco.ezlab.org/), [`CheckM2`](https://github.com/chklovski/CheckM2), or [`CheckM`](https://github.com/Ecogenomics/CheckM)
   - Assembly statistics via `assembly_stats.py` and [`QUAST`](https://github.com/ablab/quast)
   - Detection of chimerism and contamination in prokaryotic genomes with [`GUNC`](https://github.com/grp-bork/gunc)

6. **MAGs Taxonomy & Annotation**
   - Taxonomic assignment using [`sourmash`](https://github.com/sourmash-bio/sourmash) (default) or [`GTDB-Tk`](https://github.com/Ecogenomics/GTDBTk) `classify_wf` (`--bin_classifier gtdbtk`)
   - Gene calling on bins with [`Bakta`](https://github.com/oschwengers/bakta) or [`Prokka`](https://github.com/tseemann/prokka)

7. **Typing & Targeted Subworkflows**
   - Bins classified as `d__Bacteria` (or genome FASTAs given with `--genome_input`) are routed by their GTDB lineage into per-genome workflows. Routing can be tuned per lineage with `--bacterial_decision_table`, and every tool can be turned off (`--skip_<tool>`):

   **7a. General Bacteria**
   - Virulence gene detection via [`VirulenceFinder`](https://bitbucket.org/genomicepidemiology/virulencefinder)
   - Sequence typing with [`MLST`](https://github.com/tseemann/mlst)
   - Plasmid detection via [`PlasmidFinder`](https://cge.food.dtu.dk/services/PlasmidFinder/)

   **7b. _Salmonella_ spp.**
   - In silico serotyping with [`SeqSero2`](https://github.com/denglab/SeqSero2)
   - Antigen & cgMLST allele calling via [`SISTR`](https://github.com/phac-nml/sistr_cmd)
   - *S*. Typhi lineage & AMR genotyping using [`Mykrobe`](https://github.com/Mykrobe-tools/mykrobe) + [`GenoTyphi`](https://github.com/typhoidgenomics/genotyphi)
   - *S.* Paratyphi A lineage & mutation using [`Paratype`](https://github.com/CHRF-Genomics/Paratype)

   **7c. _Klebsiella_ spp.**
   - Pathogenicity & resistance profiling with [`Kleborate`](https://github.com/klebgenomics/Kleborate) v3 (`kpsc`, `kosc` or `escherichia` preset chosen from the lineage)

8. **Antimicrobial Resistance Profiling**
   - AMR gene/mutation detection via [`AMRFinderPlus`](https://github.com/ncbi/amr), [`ABRicate`](https://github.com/tseemann/abricate), [`RGI`](https://github.com/arpcard/rgi), [`ResFinder`](http://genepi.food.dtu.dk/resfinder) with [`PointFinder`](https://bitbucket.org/genomicepidemiology/pointfinder) and DisinFinder, [`DeepARG`](https://github.com/gaarangoa/deeparg)
   - Consolidation of AMR outputs using [`hAMRonization`](https://github.com/pha4ge/hAMRonization) & [`ARGNorm`](https://github.com/BigDataBiology/argNorm)

9. **Reporting**
   - One [`MultiQC`](https://multiqc.info/) report for the whole run (read QC, profiles, RGI bwt, assemblies, contigs, bins and bacterial genomes), with the software versions of every tool and the parameters that differ from the defaults.
