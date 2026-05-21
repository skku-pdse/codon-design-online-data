# CoDOn — Benchmarking Datasets and Codon-Optimized Sequences

This repository contains the datasets generated and analysed in the manuscript:

> **Codon Design Online (CoDOn): a comprehensive web application of synthetic gene design with multi-criteria and multi-parameters for heterologous expression**
> Je Hun Moon, Kok Siong Ang, Dong-Yup Lee\*
> *BMC Bioinformatics* (under review). DOI: _to be added upon publication_

The CoDOn web application itself is freely accessible for non-commercial research at
**https://codondesign.com**. This repository archives **only the data** underlying the
figures and benchmarking analysis; it does not contain the CoDOn source code.

---

## How to cite this dataset

> Moon JH, Ang KS, Lee D-Y. CoDOn benchmarking datasets and codon-optimized sequences.
> Version v1.0.0. Zenodo. 2026. https://doi.org/10.5281/zenodo.XXXXXXX
>
> Concept DOI (always resolves to the latest version): https://doi.org/10.5281/zenodo.YYYYYYY

_(Replace `XXXXXXX`/`YYYYYYY` with the version DOI and concept DOI assigned by Zenodo
after the first release.)_

---

## Contents

```
codon-design-online-data/
├── README.md
├── LICENSE                       # Creative Commons Attribution 4.0 International (CC BY 4.0)
├── CITATION.cff
├── Supplementary_1.xlsx          # Supplementary Table S1 — two-criteria optimization (Fig. 4A)
├── Supplementary_2.xlsx          # Supplementary Table S2 — multi-criteria optimization (Fig. 4B)
└── sequences/
    ├── S1_insulin_Ecoli_Fig4A.fasta              # human insulin, E. coli host  (61 sequences)
    ├── S1_alpha-amylase_Scerevisiae_Fig4A.fasta  # α-amylase, S. cerevisiae host (86 sequences)
    └── S2_alpha-amylase_Scerevisiae_Fig4B.fasta  # α-amylase, S. cerevisiae host (86 sequences)
```

### Spreadsheets (`Supplementary_1.xlsx`, `Supplementary_2.xlsx`)

Each workbook has a `README` sheet plus one sheet per target protein. Columns:

| Column | Meaning |
| --- | --- |
| `Name` | `0: Initial Nucleotide Input` (reference), numbered CoDOn Pareto solutions, or `UDS: <tool>` |
| `IC Fitness (Max)` | individual-codon-usage fitness |
| `CC Fitness (Max)` | codon-context (codon-pair) fitness |
| `Hidden Stop Codons (Max)` | out-of-frame stop codon score (Supplementary 2 only) |
| `Codon Auto-Correlation (Target: 1)` | codon autocorrelation (Supplementary 2 only) |
| `Total GC Content (...)` | GC fraction and its fitness against the target |
| `Exclusion Bases (Constraint)` | restriction-site / motif exclusion constraint flag |
| `Output Sequence` | the optimized coding sequence |

`UDS` = **U**ser-**D**efined **S**equences, i.e. the reference codon-optimized outputs of
ten existing tools (JCat, OPTIMIZER, ATGme, TISIGNER, Genewiz, GeneOptimizer, GenSmart,
ExpOptimizer, IDT, VectorBuilder).

### FASTA files (`sequences/`)

The FASTA files are a convenience export of the `Output Sequence` column. Each header has
the form:

```
>{id} | host={host} | {fitness metrics} | {provenance}
```

Three provenance categories appear:

- `reference input sequence (source: Eden et al., GenBank ...)` — the wild-type input.
- `CoDOn-designed Pareto solution N` — sequences **newly generated in this study** by CoDOn.
- `benchmark tool output (tool: ...; source: Eden et al.)` — outputs of the ten existing tools.

---

## Data provenance and attribution

- **Reference (wild-type) input sequences** and the **ten benchmark-tool outputs** were
  obtained from the publicly available supplementary materials of:

  > Eden et al. *Comparative analysis of codon optimization tools advancing toward a
  > multi-criteria framework for synthetic gene design.* _(full citation in the manuscript)_

  Input GenBank accessions: human insulin **NM_001185098.2**, α-amylase **XM_013469492.1**.
  These third-party sequences are reproduced here for benchmarking and reproducibility, with
  attribution to the original authors.

- **All CoDOn-designed sequences** (the numbered Pareto solutions) were generated in this
  study using the CoDOn web application (https://codondesign.com).

---

## License

The contents of this repository are released under the
**Creative Commons Attribution 4.0 International (CC BY 4.0)** license — see [`LICENSE`](LICENSE).
You are free to share and adapt the material for any purpose, provided you give appropriate
credit. Third-party sequences (Eden et al.) remain subject to the terms of their original
publication.

> Note: this license covers **data only**. The CoDOn software/source code is maintained
> separately and is not part of this repository.

---

## Contact

Corresponding author: **Dong-Yup Lee** — School of Chemical Engineering, Sungkyunkwan
University, Suwon, Republic of Korea.
