# Heparin NMR composition analysis

Python implementation of a machine-learning-assisted analytical framework for estimating the relative molar composition of eight heparin/heparan sulfate disaccharides from **¹H NMR spectra**. The workflow combines deep-learning-assisted spectral deconvolution in Bruker TopSpin, authentic-standard peak matching, and reference-anchored non-negative matrix factorization (NMF).

## Pipeline Workflow

```mermaid
flowchart TD
    A["¹H NMR spectra"] --> B["TopSpin peak deconvolution"]
    B --> C["DSS alignment, solvent-region exclusion and normalization"]
    C --> D["Peak-level representation"]
    E["Eight authentic disaccharide standards"] --> F["Reference-anchored NMF"]
    D --> F
    F --> G["Relative disaccharide composition (mol %)"]
    G --> H["Evaluation against known mixtures, SAX-HPLC and LC-MS"]
```

## Installation

Clone the repository and create an isolated Python environment:

```bash
git clone https://github.com/whr812756608/Heparin-NMR.git
cd Heparin-NMR

python3 -m venv .venv
source .venv/bin/activate
```

The final dependency list and installation command will be provided with the analysis code.

## Input data

The study uses eight authentic unsaturated heparin disaccharide standards:

| Disaccharide | Reference sample |
| --- | --- |
| D2S6 | HD001 |
| D2S0 | HD002 |
| D2A6 | HD003 |
| D0S6 | HD004 |
| D0S0 | HD005 |
| D0A0 | HD006 |
| D2A0 | HD007 |
| D0A6 | HD008 |

The experimental datasets comprise:

- **Q1–Q6:** six defined four-component mixtures used for analytical parameter selection.
- **O1–O2:** two defined eight-component mixtures used for evaluation.
- **Heparin samples:** porcine, bovine and ovine heparin, and 2-O,3-O-desulfated heparin (ODSH).

The planned data release includes the raw NMR spectral data, exported TopSpin deconvoluted peak lists, reference mixture compositions and quantitative comparison data.

## Run the pipeline

The Python analysis starts from exported deconvoluted peak lists. Spectral deconvolution in Bruker TopSpin is a separate preprocessing step.

The computational workflow comprises:

1. Load the authentic-standard and sample peak lists.
2. Align chemical shifts to DSS, exclude the residual solvent region and normalize spectral features.
3. Construct peak-level representations using the authentic reference standards.
4. Perform reference-anchored NMF compositional analysis.
5. Evaluate the estimated molar compositions and save quantitative results.

Executable commands and the selected analytical parameters will be documented when the manuscript analysis code is deposited.

## Repository structure

Planned layout for the reproducibility package:

```text
Heparin-NMR/
├── README.md
├── requirements.txt
├── configs/
├── src/
├── scripts/
├── data/
│   ├── raw_nmr/
│   ├── deconvoluted/
│   └── compositions/
└── results/
```

## Outputs

| Output directory | Description |
| --- | --- |
| `results/` | Quantitative disaccharide composition estimates and comparison results |

## Data and code availability

This repository is being prepared to host the experimental NMR data and source code associated with the manuscript. The datasets and executable analysis pipeline are not yet deposited.

## Citation

The manuscript citation and corresponding software release information will be added when available.
