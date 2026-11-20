# Overview

<p align="center">
  <img src="https://raw.githubusercontent.com/tnmquann/microcosm/main/docs/images/microcosm_currentbeta_cleaned_metromap_light.png" width="85%" alt="microcosm workflow"/>
</p>

microcosm has three routes that share the same read preprocessing and the same report. Pick one per run:

| Route | Use it to | Switch |
| :--- | :--- | :--- |
| **Read-based** | profile the community and find AMR genes from the reads | `--enable_readbase` |
| **Assembly-based** | recover and characterise genomes (MAGs), optionally typing the bacterial ones | default (+ `--enable_bacterial_downstream`) |
| **Genome input** | type and screen your own genome FASTA files | `--genome_input` |

Planned features are listed in the [Roadmap](https://github.com/tnmquann/microcosm/wiki/Roadmap).

## The stages

| # | Stage | Tools | Route |
| :-: | :--- | :--- | :--- |
| 1 | **Read QC and decontamination** | [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [fastp](https://github.com/OpenGene/fastp), [hostile](https://github.com/bede/hostile) | read, assembly |
| 2 | **Read-based profiling** | [sourmash](https://github.com/sourmash-bio/sourmash) + [YACHT](https://github.com/KoslickiLab/YACHT), [sylph](https://github.com/bluenote-1577/sylph) + [sylph-tax](https://github.com/bluenote-1577/sylph-tax), [RGI bwt](https://github.com/arpcard/rgi/blob/master/docs/rgi_bwt.rst) | read |
| 3 | **Assembly and contigs** | [MEGAHIT](https://github.com/voutcn/megahit), [metaSPAdes](https://github.com/ablab/spades), [QUAST](https://github.com/ablab/quast), [SeqKit](https://github.com/shenwei356/seqkit), [samtools](https://github.com/samtools/samtools), [Pyrodigal](https://github.com/althonos/pyrodigal) / [Prokka](https://github.com/tseemann/prokka), [geNomad](https://github.com/apcamargo/genomad), [Tiara](https://github.com/ibe-uw/tiara), [skani](https://github.com/bluenote-1577/skani) | assembly |
| 4 | **Read mapping** (once per assembly) | [Bowtie2](https://github.com/BenLangmead/bowtie2) (default) or [BWA-MEM2](https://github.com/bwa-mem2/bwa-mem2) | assembly |
| 5 | **Binning and refinement** | [MetaBAT2](https://bitbucket.org/berkeleylab/metabat), [MaxBin2](https://sourceforge.net/projects/maxbin2/), [COMEBin](https://github.com/ziyewang/COMEBin), [SemiBin2](https://github.com/BigDataBiology/SemiBin), [CONCOCT](https://github.com/BinPro/CONCOCT), [VAMB](https://github.com/RasmussenLab/vamb); [Binette](https://github.com/genotoul-bioinfo/Binette) / [DAS Tool](https://github.com/cmks/DAS_Tool) | assembly |
| 6 | **Bin quality** | [CheckM2](https://github.com/chklovski/CheckM2), [CheckM](https://github.com/Ecogenomics/CheckM), [BUSCO](https://busco.ezlab.org/), [GUNC](https://github.com/grp-bork/gunc), QUAST, `assembly_stats.py`, Tiara | assembly |
| 7 | **Bin annotation and taxonomy** | [Prokka](https://github.com/tseemann/prokka) / [Bakta](https://github.com/oschwengers/bakta); [sourmash](https://github.com/sourmash-bio/sourmash) / [GTDB-Tk](https://github.com/Ecogenomics/GTDBTk) | assembly |
| 8 | **Bacterial genome analysis** | typing, AMR, *Klebsiella* and *Salmonella* (below) | assembly, genome input |
| 9 | **Report** | [MultiQC](https://multiqc.info/), software versions, run summary | all |

## Bacterial genome analysis

Each genome classified as `d__Bacteria` (from its GTDB lineage) is routed to the tools for its lineage. Routing can be tuned per lineage with `--bacterial_decision_table`, and every tool can be turned off with `--skip_<tool>`.

<table>
<tr>
<th width="25%">General typing</th><th width="25%">AMR</th><th width="25%"><i>Klebsiella</i> / <i>Escherichia</i></th><th width="25%"><i>Salmonella</i></th>
</tr>
<tr>
<td valign="top">

- [MLST](https://github.com/tseemann/mlst)
- [VirulenceFinder](https://bitbucket.org/genomicepidemiology/virulencefinder)
- [PlasmidFinder](https://bitbucket.org/genomicepidemiology/plasmidfinder)

</td>
<td valign="top">

- [AMRFinderPlus](https://github.com/ncbi/amr)
- [ABRicate](https://github.com/tseemann/abricate)
- [RGI](https://github.com/arpcard/rgi)
- [ResFinder](http://genepi.food.dtu.dk/resfinder) + PointFinder + DisinFinder
- [DeepARG](https://github.com/gaarangoa/deeparg)
- → [hAMRonization](https://github.com/pha4ge/hAMRonization), [ARGnorm](https://github.com/BigDataBiology/argNorm)

</td>
<td valign="top">

- [Kleborate](https://github.com/klebgenomics/Kleborate) v3, preset from the lineage (`kpsc`, `kosc`, `escherichia`)

</td>
<td valign="top">

- [SISTR](https://github.com/phac-nml/sistr_cmd), [SeqSero2](https://github.com/denglab/SeqSero2)
- Typhi → [Mykrobe](https://github.com/Mykrobe-tools/mykrobe) + [GenoTyphi](https://github.com/typhoidgenomics/genotyphi)
- Paratyphi A → [Paratype](https://github.com/CHRF-Genomics/Paratype)

</td>
</tr>
</table>

Next: [Installation](https://github.com/tnmquann/microcosm/wiki/Installation) or [Quick start](https://github.com/tnmquann/microcosm/wiki/Quick-start).
