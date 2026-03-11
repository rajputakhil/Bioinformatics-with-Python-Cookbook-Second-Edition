# CLAUDE.md — AI Assistant Guide

This file provides context for AI assistants (e.g., Claude) working in this repository. It documents the codebase structure, conventions, and workflows.

---

## Repository Overview

**Bioinformatics with Python Cookbook, Second Edition** is a Packt Publishing educational resource covering Python-based bioinformatics across 11 chapters. It is structured as a collection of self-contained, recipe-style Jupyter notebooks supported by utility Python scripts, sample data files, and Docker-based reproducibility tooling.

- **License:** MIT (Copyright 2018 Packt)
- **Primary language:** Python (3.x)
- **Primary format:** Jupyter Notebooks (`.ipynb`)
- **Entry points:** `Welcome.ipynb` (chapter index), `Datasets.ipynb` (external data downloads)

---

## Directory Structure

```
.
├── Welcome.ipynb              # Indexed guide to all chapters
├── Datasets.ipynb             # External dataset FTP download links
├── README.md                  # Book description, requirements, author info
├── LICENSE                    # MIT License
├── docker/
│   └── Dockerfile             # Anaconda3-based reproducible environment
├── Chapter01/                 # Python and R integration (rpy2)
├── Chapter02/                 # Next Generation Sequencing (NGS)
├── Chapter03/                 # Genomics (references, annotations, ontology)
├── Chapter04/                 # Population Genetics (PLINK, PCA, admixture)
├── Chapter05/                 # Population Simulation (SimuPOP)
├── Chapter06/                 # Phylogenetics (alignment, trees, visualization)
├── Chapter07/                 # Proteomics (PDB, PyMol, mass spec)
├── Chapter08/                 # Advanced Pipelines (Airflow, Galaxy)
├── Chapter09/                 # Large-Scale Data (Dask, Spark, HDF5, Parquet)
├── Chapter10/                 # Other Topics (metagenomics, biodiversity, ML)
└── Chapter11/                 # Machine Learning (decision trees, SVM, neural nets)
```

---

## Chapter Summaries

| Chapter | Topic | Key Libraries |
|---------|-------|---------------|
| 01 | Python & R integration | `rpy2` |
| 02 | NGS sequence processing | `BioPython`, `pysam`, `PyVCF`, `HTSeq` |
| 03 | Genomics & annotations | `BioPython`, `gffutils`, `Ensembl REST API` |
| 04 | Population genetics | `PLINK`, `genepop`, `scikit-allel`, `pandas` |
| 05 | Population simulation | `SimuPOP` |
| 06 | Phylogenetics | `DendroPy`, `BioPython`, `matplotlib` |
| 07 | Proteomics & structure | `Bio.PDB`, `PyMol`, `reportlab` |
| 08 | Workflow orchestration | `Apache Airflow`, `bioblend` (Galaxy API) |
| 09 | High-performance computing | `Dask`, `PySpark`, `HDF5`, `Cython`, `Numba` |
| 10 | Metagenomics, biodiversity | `QIIME2`, `GBIF API`, `Cytoscape` |
| 11 | Machine learning | `scikit-learn`, `pandas`, `matplotlib` |

---

## File Types

| Extension | Usage |
|-----------|-------|
| `.ipynb` | Jupyter notebooks (primary content, 59 files) |
| `.py` | Utility scripts (Galaxy tools, Airflow DAGs, PyMol scripts) |
| `.bed` | Genomic coordinate files (BED format) |
| `.yaml` | Galaxy server configuration |
| `.xml` | Galaxy tool wrapper definition |
| `.tsv` | Tab-separated sample data |
| `.gz` | Compressed genomic data |
| `hapmap*.P`, `hapmap*.Q` | PLINK-format population genetics output |
| `admix.*` | ADMIXTURE software results |

---

## Key Libraries and Tools

### Bioinformatics
- **BioPython** (1.70) — sequence analysis, PDB parsing, phylogenetics
- **pysam** — BAM/SAM file I/O
- **PyVCF** — VCF variant calling format
- **HTSeq** — high-throughput sequencing analysis
- **DendroPy** — phylogenetic tree processing
- **gffutils** — GFF/GTF annotation parsing
- **SimuPOP** — forward-time population simulation
- **QIIME2** — microbiome community analysis

### Data Analysis
- **pandas**, **NumPy**, **SciPy** — data manipulation and numerics
- **scikit-learn** — machine learning
- **statsmodels** — statistical modeling
- **matplotlib**, **seaborn** — visualization
- **NetworkX** — network/graph analysis

### Structural Biology
- **PyMol** — protein structure visualization (`Chapter07/PyMol_Intro.py`, `PyMol_Movie.py`)
- **Bio.PDB** — PDB file parsing

### High-Performance / Big Data
- **Dask** — distributed arrays and DataFrames
- **PySpark** — large-scale data processing
- **HDF5** (`h5py`) — hierarchical binary data format
- **Parquet** — columnar storage via `pyarrow` or `fastparquet`
- **Cython**, **Numba** — compiled/JIT performance optimization

### Workflow Orchestration
- **Apache Airflow** — DAG-based pipeline orchestration (`Chapter08/pipelines/airflow/`)
- **bioblend** — Galaxy API client (`Chapter08/pipelines/galaxy/`)
- **Galaxy** — web-based bioinformatics workflow platform

### Utilities
- **rpy2** — R language integration
- **ruamel.yaml** — YAML parsing
- **cryptography** (Fernet) — credential encryption for Galaxy config
- **pexpect** — interactive process control
- **reportlab** — PDF generation

---

## Development Environment

### Docker (Recommended)

The repository includes a Docker setup for reproducibility:

```bash
# Build the image
docker build -t bioinformatics-cookbook docker/

# Run a Jupyter server
docker run -p 8888:8888 bioinformatics-cookbook
```

The `docker/Dockerfile` is based on `continuumio/anaconda3:5.2.0` and installs required bioinformatics tools.

### Local Setup (Conda)

Refer to `README.md` for environment setup. The book targets:
- Python 3.x (Anaconda distribution recommended)
- Jupyter Notebook

Many chapters require external command-line tools (e.g., PLINK, ADMIXTURE, QIIME2) and may need additional system-level installation.

---

## Notebook Conventions

- **Self-contained recipes:** Each notebook is designed to run independently. Data is either included in the repository or downloaded at the start of the notebook.
- **Progressive complexity:** Within each chapter, notebooks increase in complexity.
- **Inline documentation:** Explanatory text is woven into notebooks as Markdown cells.
- **External data:** Large genomic datasets are fetched from FTP/HTTP; `Datasets.ipynb` catalogs all external sources.
- **No test harness:** Notebooks are educational; there is no automated test suite.

---

## Python Script Conventions

Standalone `.py` scripts have specific roles:

| Script | Location | Purpose |
|--------|----------|---------|
| `api.py` | `Chapter08/pipelines/galaxy/` | Galaxy API interaction via bioblend |
| `encrypt.py` | `Chapter08/pipelines/galaxy/` | Encrypt Galaxy YAML credentials |
| `bed_analyzer.py` | `Chapter08/pipelines/galaxy/tool/` | Galaxy tool wrapper for BED analysis |
| `create_tasks.py` | `Chapter08/pipelines/airflow/` | Airflow DAG definition |
| `PyMol_Intro.py` | `Chapter07/` | PyMol structure visualization script |
| `PyMol_Movie.py` | `Chapter07/` | PyMol movie/animation generation |
| `clean_sample.py` | `Chapter10/` | Sample data cleaning utility |
| `merge.py` | `Chapter10/` | Data merging utility |

---

## Git Workflow

- **Main branch:** `master`
- **Feature branches:** Prefixed with `claude/` (e.g., `claude/add-claude-documentation-XBiDH`)
- **Commit style:** Descriptive, imperative-mood messages (e.g., "Add CLAUDE.md documentation")
- **No CI/CD pipelines** are configured; reproducibility relies on Docker.

When making changes:
1. Work on the designated feature branch (never push directly to `master` without permission)
2. Commit with clear messages describing what changed and why
3. Push with `git push -u origin <branch-name>`

---

## Common Tasks for AI Assistants

### Adding or Updating Notebook Content
- Follow the existing recipe/chapter structure
- Keep notebooks self-contained (include data download steps if needed)
- Use Markdown cells to explain each step
- Prefer `pandas`, `matplotlib`/`seaborn` for data display and plotting

### Modifying Pipeline Code
- Galaxy tool wrappers live in `Chapter08/pipelines/galaxy/tool/`
- Airflow DAGs live in `Chapter08/pipelines/airflow/`
- Keep Galaxy XML tool definitions in sync with corresponding Python scripts

### Working with Genomic Data Formats
- BAM/SAM: use `pysam`
- VCF: use `PyVCF` or `pysam`
- BED: use `HTSeq` or `pandas`
- FASTQ: use `BioPython` (`SeqIO`)
- GFF/GTF: use `gffutils`

### Structural Biology Scripts (PyMol)
- `Chapter07/PyMol_Intro.py` and `PyMol_Movie.py` require PyMol to be installed and available as `pymol`
- These are standalone scripts, not notebooks

---

## Caveats and Known Constraints

- Some notebooks require external tools not bundled in the Docker image (e.g., ADMIXTURE, QIIME2, Germline). Check each chapter's README or notebook preamble.
- Galaxy credentials in `galaxy.yaml` use localhost defaults and should be updated for real deployments (use `encrypt.py` for credential encryption).
- The `SimuPOP` library (Chapter 5) may have installation challenges on modern Python versions — see the SimuPOP documentation for updated install instructions.
- Large datasets are not stored in the repository; they must be fetched at runtime per `Datasets.ipynb`.
- The repository was authored for Python 3 but some notebooks may use Python 2-style idioms — verify compatibility as needed.
