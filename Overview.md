## Table of Contents
- [Table of Contents](#table-of-contents)
- [Workflow Diagram ](#workflow-diagram-)
- [Pipeline Description ](#pipeline-description-)

---

## Workflow Diagram <a name="workflow-diagram"></a>

<p align="center">
  <img src="https://github.com/tnmquann/profiler_sourmash/blob/main/docs/images/metaflow_currentbeta_cleaned_metromap_light.png" width="70%" alt="metaflow workflow diagram"/>
</p>

---

## Pipeline Description <a name="pipeline-description"></a>

The **metaflow** pipeline performs end-to-end metagenomic analysis of Illumina short‐read data in eight major stages:

1. **Read Decontamination & Quality Control**  
   - Pre-QC assessment with [`FastQC`](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)  
   - Adapter and quality trimming via [`fastp`](https://github.com/OpenGene/fastp)  
   - Host‐read removal using [`hostile`](https://github.com/bede/hostile) and [`BWA-MEM2`](https://github.com/BenLangmead/bowtie2)  
   - Depth normalization with [`BBNorm`](https://sourceforge.net/projects/bbmap/)

2. **Read-Based Taxonomic Classification**  
   - Classification using [`sourmash`](https://github.com/sourmash-bio/sourmash) + [`YACHT`](https://github.com/KoslickiLab/YACHT)  
   - Alternative profiling with [`sylph`](https://github.com/bluenote-1577/sylph)  
   - Profile harmonization via `merged_yacht_sourmash.py` and [`sylph-tax`](https://github.com/bluenote-1577/sylph-tax)  
   - Final aggregation using [`taxpasta`](https://taxpasta.readthedocs.io/en/latest/)

3. **De Novo Assembly, Contig Evaluation & Annotation**  
   - Assembly with [`MEGAHIT`](https://github.com/voutcn/megahit) or [`metaSPAdes`](https://github.com/ablab/spades)  
   - Quality metrics via [`QUAST`](https://github.com/ablab/quast)  
   - Domain classification using [`Tiara`](https://github.com/ibe-uw/tiara)  
   - Gene prediction with [`Prodigal`](https://github.com/hyattpd/Prodigal)  
   - Viral, proviral & plasmid detection by [`geNomad`](https://github.com/apcamargo/genomad)  
   - Contig taxonomy via [`skani`](https://github.com/bluenote-1577/skani)  
   - Sequence metrics (length, GC) with [`seqkit`](https://github.com/shenwei356/seqkit)  
   - Coverage calculation using [`samtools`](https://github.com/samtools/samtools)

4. **Assembly Binning & Refinement**  
   - Initial binning with [`SemiBin2`](https://github.com/BigDataBiology/SemiBin), [`MaxBin2`](https://kbase.us/applist/apps/kb_maxbin/run_maxbin2/release), [`MetaBAT2`](https://pmc.ncbi.nlm.nih.gov/articles/PMC6662567/), [`COMEBin`](https://github.com/ziyewang/COMEBin), [`CompleteBin`](https://github.com/zoubohao/CompleteBin) or [`CONCOCT`](https://github.com/BinPro/CONCOCT)  
   - Refinement via [`Binette`](https://github.com/genotoul-bioinfo/Binette) or [`DAS Tool`](https://github.com/cmks/DAS_Tool)

5. **Bin Quality Control**  
   - Completeness/contamination checks with [`BUSCO`](https://busco.ezlab.org/) or [`CheckM2`](https://github.com/chklovski/CheckM2)  
   - Assembly statistics via `assembly_stats.py`  
   - Merging bin & contig QC into unified summaries

6. **MAG Taxonomy & Annotation**  
   - Taxonomic assignment using [`sourmash`](https://github.com/sourmash-bio/sourmash) or [`GTDB-Tk`](https://github.com/Ecogenomics/GTDBTk)  
   - Gene calling on bins with [`Prodigal`](https://github.com/hyattpd/Prodigal)

7. **Typing & Targeted Subworkflows**  
   - Subset MAGs of interest with `filter_gtdbtk.py`, then dispatch into per-MAG workflows:

   **7a. General Bacteria**  
   - Virulence gene detection via [`VirulenceFinder`](https://bitbucket.org/genomicepidemiology/virulencefinder)  
   - Sequence typing with [`MLST`](https://github.com/tseemann/mlst)  
   - Gene screening using [`BLASTN`](https://blast.ncbi.nlm.nih.gov/Blast.cgi)  
   - Plasmid detection via [`PlasmidFinder`](https://cge.food.dtu.dk/services/PlasmidFinder/)

   **7b. _Salmonella_ spp.**  
   - In silico serotyping with [`SeqSero2`](https://github.com/denglab/SeqSero2)  
   - Antigen & cgMLST allele calling via [`SISTR`](https://github.com/phac-nml/sistr_cmd)  
   - *S. Typhi* lineage & AMR genotyping using [`genotyphi`](https://github.com/typhoidgenomics/genotyphi)

   **7c. _Klebsiella_ spp.**  
   - Pathogenicity & resistance profiling of KpSC with [`Kleborate`](https://github.com/klebgenomics/Kleborate)

8. **Antimicrobial Resistance Profiling**  
   - AMR gene/mutation detection via [`AMRFinderPlus`](https://github.com/ncbi/amr), [`ABRicate`](https://github.com/tseemann/abricate), [`RGI`](https://github.com/arpcard/rgi), [`ResFinder`](http://genepi.food.dtu.dk/resfinder), [`DeepARG`](https://github.com/gaarangoa/deeparg), [`PointFinder`](https://bitbucket.org/genomicepidemiology/pointfinder)  
   - Consolidation of AMR outputs using [`hAMRonization`](https://github.com/pha4ge/hAMRonization) & [`ARGNorm`](https://github.com/BigDataBiology/argNorm)

> All major results are merged into a comprehensive summary report for easy review and downstream analysis.  
