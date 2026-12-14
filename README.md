# Python Learning Project

A 16-week plan for learning Python and its libraries for AI and machine learning, biological and chemical analysis, translational medicine, neuroimaging, and computational biology.

## Setup

```
mamba env create -f environment.yml
mamba activate pybio
python -c "import numpy, pandas, sklearn; print('ok')"
```

If `pybio` already exists, use `mamba env update -n pybio -f environment.yml` instead.

## Weeks

| Week | Folder | Topic | Deliverable |
| --- | --- | --- | --- |
| 0 | [week00](week00/) | Setup | hello.py |
| 1 | [week01](week01/) | Python core: types, control flow, functions | Sequence-utilities module with tests |
| 2 | [week02](week02/) | Data structures, files, errors, classes | FASTA-style file parser |
| 3 | [week03](week03/) | NumPy and first pandas | Cleaned lab-measurement table |
| 4 | [week04](week04/) | pandas in depth and plotting | Exploratory report notebook |
| 5 | [week05](week05/) | Statistics for biomedical data | Group-comparison analysis |
| 6 | [week06](week06/) | Supervised learning workflow | Classifier with cross-validation |
| 7 | [week07](week07/) | Model quality, leakage, interpretation | Model comparison and error analysis |
| 8 | [week08](week08/) | Deep learning basics | Small neural network, trained from scratch |
| 9 | [week09](week09/) | Sequences and bioinformatics (Biopython) | Sequence analysis notebook |
| 10 | [week10](week10/) | Cheminformatics (RDKit) | Molecular property model |
| 11 | [week11](week11/) | Expression data and single-cell (scanpy) | Clustered cell-type map |
| 12 | [week12](week12/) | Translational medicine: cohorts and survival (lifelines) | Biomarker and survival analysis |
| 13 | [week13](week13/) | Neuroimaging data (nibabel, nilearn) | Brain image masking and ROI summary |
| 14 | [week14](week14/) | Connectivity, decoding, EEG (nilearn, MNE) | Connectivity matrix and decoder |
| 15 | [week15](week15/) | Capstone | Reproducible project in the repo |
| 16 | [week16](week16/) | Buffer, review, polish | Catch-up, README, final tag |

Reusable code goes in `src/`, the capstone results notebook in `notebooks/`, and downloaded data in `data/raw/` (not tracked by Git).
