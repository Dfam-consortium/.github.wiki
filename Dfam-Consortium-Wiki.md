## 🧬 Welcome to the Dfam Consortium Wiki!

This page gives a high-level overview of the projects in the [Dfam-consortium](https://github.com/Dfam-consortium) organization. Installation, usage and release notes are kept in each project's own repository.

## What is Dfam?

Transposable elements (TEs), also called interspersed repeats, make up a large share of most eukaryotic genomes. [Dfam](https://dfam.org) is an open collection of TE families. Each family is represented by a **seed alignment** of representative copies, and from it a **profile HMM** and a **consensus sequence** are built. The Dfam website describes each family and provides genome annotations for a set of core genomes. The HMMs and consensus sequences can be downloaded and used to annotate or mask repeats in new genomes. Researchers can also submit their own curated TE libraries to Dfam.

## 🚀 Getting started

Most people come here for one of four tasks:

| I want to… | Use |
|---|---|
| Download and query Dfam family consensus sequence or pHMMs | [FamDB](https://github.com/Dfam-consortium/FamDB) |
| Curate TE families and submit them to Dfam | [dfam-curator](https://github.com/Dfam-consortium/dfam-curator) |
| Annotate or mask repeats in a genome | [RepeatMasker](https://github.com/Dfam-consortium/RepeatMasker) |
| Build a repeat library for a newly sequenced genome | [RepeatModeler](https://github.com/Dfam-consortium/RepeatModeler) |

The simplest way to get RepeatMasker, RepeatModeler, dfam-curator and their dependencies is the [TETools](https://github.com/Dfam-consortium/TETools) container (apptainer or docker).

A typical project follows this path:

**RepeatModeler** (discover families) → **dfam-curator** (refine and submit) → **RepeatMasker + Dfam** (annotate genomes)

## 🛠️ Core tools

### [RepeatMasker](https://github.com/Dfam-consortium/RepeatMasker)
RepeatMasker screens DNA sequences for interspersed repeats and low-complexity DNA. It reports a detailed annotation of each repeat and can output a masked copy of the sequence. It searches against libraries of known repeat families, such as Dfam or a custom library, using sequence search engines such as RMBlast or HMMER.

### [RepeatModeler](https://github.com/Dfam-consortium/RepeatModeler)
RepeatModeler is a de novo repeat family discovery pipeline. It combines several discovery methods, refines the families it finds into consensus models and classifies them, producing a TE library for a genome. That library can be used directly with RepeatMasker or curated further.

### [TETools](https://github.com/Dfam-consortium/TETools)
TETools is a Docker/Singularity container that bundles RepeatMasker, RepeatModeler and their dependencies, so they can be run without installing each tool separately.

### [FamDB](https://github.com/Dfam-consortium/FamDB)
FamDB is an HDF5 export format for Dfam releases.  It contains family consensus sequences, pHMMs, metatadata and a full copy of the NCBI Taxonomy database to support extracting taxa-specific libraries.  The data is partitioned to support downloading only the types of models or clades of interest.  The package comes with tools for downloading the partitions, and querying the data.

### [dfam-curator](https://github.com/Dfam-consortium/dfam-curator)
dfam-curator is a toolkit for viewing, validating, editing and repairing TE seed alignments in Stockholm format before they are submitted to Dfam. Its [seed alignment guide](https://github.com/Dfam-consortium/dfam-curator/blob/main/Dfam_Seeds.md) describes the format and metadata Dfam expects.  The suite also includes a tool for building/refining/extending seed alignments from copies of a TE family using Iterative Consensus-Anchored Alignment (te-composer).

## Supporting projects

### 🔍 Repeat discovery tools
- **[RepeatScout](https://github.com/Dfam-consortium/RepeatScout)** is a de novo repeat family finder that works from high-frequency k-mers. RepeatModeler uses it.
- **[RECON](https://github.com/Dfam-consortium/RECON)** clusters genome self-alignments into repeat families. This is an extended version used by RepeatModeler.
- **[RepeatAfterMe](https://github.com/Dfam-consortium/RepeatAfterMe)** extends partial repeat MSAs toward the full-length element.

### 🧩 Alignment and search
- **[RMBlast](https://github.com/Dfam-consortium/RMBlast)** is the home of our variation on the NCBI blastn aligner.

### 📚 Libraries and formats
- **[dfam-lib](https://github.com/Dfam-consortium/dfam-lib)** is a Rust library of alignment, consensus-calling and file-format routines shared by the curation tools.
- **[Smitten](https://github.com/Dfam-consortium/Smitten)** defines the sequence identifier format (for example `assembly:sequence:start-end_strand`) and provides parsers for it.
- **[comsa-rs](https://github.com/Dfam-consortium/comsa-rs)** A Rust port of the CoMSA compression format for Stockholm files.
- **[bpaf-format](https://github.com/Dfam-consortium/bpaf-format)** A generic binary pairwise alignment format.
- **[hmmpack](https://github.com/Dfam-consortium/hmmpack)** A prototype compressor/decompressor for HMMER pHMM files.

### ⚙️ Pipelines
- **[RepeatMasker_Nextflow](https://github.com/Dfam-consortium/RepeatMasker_Nextflow)** is a Nextflow workflow for running RepeatMasker across a compute cluster.

### 📊 Dfam website and visualization
- **[Dfam-Portal](https://github.com/Dfam-consortium/Dfam-Portal)** is the Angular web application behind [dfam.org](https://dfam.org).
- **[DfamTEBrowser](https://github.com/Dfam-consortium/DfamTEBrowser)** is a genome browser for TE families.
- **[dfam_igv.js](https://github.com/Dfam-consortium/dfam_igv.js)** is an embeddable genome viewer based on igv.js, with Dfam extensions.
- **[TE_Idx](https://github.com/Dfam-consortium/TE_Idx)** indexes and serves genome annotation data for the website.
- **[AlignmentSummaryViewer](https://github.com/Dfam-consortium/AlignmentSummaryViewer)**, **[HMM_Logos](https://github.com/Dfam-consortium/HMM_Logos)** and **[Karyotype](https://github.com/Dfam-consortium/Karyotype)** are visualization components for alignments, HMM logos and karyotype plots.
- **[Dfam-js](https://github.com/Dfam-consortium/Dfam-js)** is a legacy JavaScript library for Dfam data.

### 🧪 Benchmarking Tools and Research Code ###
- **[TEForwardEvolve](https://github.com/Dfam-consortium/TEForwardEvolve)** is a forward-evolution TE sequence simulator, used to benchmark multiple sequence alignment tools.
- **[rusted-garlic](https://github.com/Dfam-consortium/rusted-garlic)** A rust implementation of GARLIC. It builds a model from a real genome and generates synthetic sequence that matches its GC isochores, k-mer composition, and optionally TE and simple-repeat content.
- **[tss_prefilter](https://github.com/Dfam-consortium/tss_prefilter)** is a tensor slide sketch prefilter for speeding up sequence alignment.

### Biolerplate
- **[dfam-boilerplate](https://github.com/Dfam-consortium/dfam-boilerplate)** holds templates and coding standards for Dfam projects.

### Paper Data
- **[dfam40-dmel-paper](https://github.com/Dfam-consortium/dfam40-dmel-paper)** contains the scripts for the Dfam 4.0 *Drosophila melanogaster* TE library paper.

### Deprecated
- **[polyA](https://github.com/Dfam-consortium/polyA)** adjudicates competing and overlapping sequence annotations.
- **[DisCoord](https://github.com/Dfam-consortium/DisCoord)** validates and fixes sequence coordinates in FASTA and Stockholm files -- this is a legacy project and has been rolled into dfam-curator
