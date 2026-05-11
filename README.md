# CryptoEntropy: Datasets for Economic Efficiency Analysis

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15743397.svg)](https://doi.org/10.5281/zenodo.15743397)
![Data License: CC BY 4.0](https://img.shields.io/badge/data%20license-CC--BY--4.0-lightgrey.svg)
![Code License: MIT](https://img.shields.io/badge/code%20license-MIT-blue.svg)

CryptoEntropy contains normalized and entropy-based datasets used to evaluate the economic efficiency of major cryptocurrencies through an Entropy-Balance index (EB-index) approach.

The repository is associated with the DLT2025 paper:

> Vincenzo P. Di Perna, Michele Foderaro, Francesco Fabris, Marco Bernardo.  
> **An Entropy-Based Approach to Evaluating the Economic Efficiency of Cryptocurrencies.**  
> DLT2025: 7th Distributed Ledger Technology Workshop, Pizzo, Italy, 2025.  
> CEUR-WS Proceedings, Vol. 4105.  
> <https://ceur-ws.org/Vol-4105/paper09.pdf>

The public archival dataset is available on Zenodo:

> **CryptoEntropy: Datasets for Economic Efficiency Analysis**, Version v3.  
> DOI: <https://doi.org/10.5281/zenodo.15743397>

## What this repository contains

This repository contains the public, derived datasets needed to reproduce and inspect the figures and entropy-based analyses associated with the paper.

It includes:

- normalized cryptocurrency metrics;
- entropy input datasets for each asset/set combination;
- probability distributions used in the entropy computation;
- entropy and normalized weighted entropy time series;
- a Python script for regenerating the main figures from the released datasets.

The repository does **not** include the original/raw Coin Metrics data. Only normalized and derived datasets are released.

## Assets

The released datasets cover six major cryptoassets:

| Symbol | Asset |
|---|---|
| `btc` | Bitcoin |
| `eth` | Ethereum |
| `xrp` | XRP / Ripple |
| `usdc` | USD Coin |
| `doge` | Dogecoin |
| `ada` | Cardano |

## Repository structure

```text
.
├── README.md
├── CITATION.cff
├── LICENSE
├── LICENSE-CODE
├── requirements.txt
├── plotter.py
├── datasets/
│   ├── README.md
│   ├── normalized/
│   └── entropy/
└── docs/
    ├── data_dictionary.md
    ├── methodology.md
    └── dashboard_notes.md
```

## Dataset folders

### `datasets/normalized/`

Contains normalized CSV files. Most files follow this structure:

```text
time, ada, btc, doge, eth, usdc, xrp
```

Some metrics do not include USDC when the corresponding metric is unavailable or not applicable.

### `datasets/entropy/`

Contains asset-level entropy datasets organized by asset and attribute set.

Common file patterns are:

```text
{asset}_{set}.csv
{asset}_{set}-prob.csv
{asset}_{set}-entr.csv
{asset}_{set}-weight-entr.csv
entropy_{asset}_{set}.csv
norm_weighted_entropy_{asset}_{set}.csv
```

For example:

```text
btc_set1.csv
btc_set1-prob.csv
entropy_btc_set1.csv
norm_weighted_entropy_btc_set1.csv
```

Available sets:

- `set1`
- `set2`
- `set3`

Note: USDC has `set1` and `set2`, but not `set3`.

## Reproducing the figures

Create a Python environment and install the required packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run:

```bash
python3 plotter.py
```

The script creates an `img/` folder with PNG and PDF outputs.

Optional arguments:

```bash
python3 plotter.py --help
```

Example:

```bash
python3 plotter.py --sets set1 set2 --assets btc eth xrp
```

## Data provenance and usage notes

The original on-chain metrics were sourced from Coin Metrics. The raw Coin Metrics data are not redistributed in this repository. The released files are normalized and entropy-derived datasets prepared for research reproducibility and independent analysis.

When reusing this repository, please cite both:

1. the Zenodo dataset DOI; and
2. the DLT2025 paper associated with the methodology and results.

## Licenses

The repository uses a split-license structure:

- **Datasets and documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.
- **Python code:** MIT License. See `LICENSE-CODE`.

## Suggested citation

```bibtex
@dataset{diperna_cryptoentropy_2025,
  author    = {Di Perna, Vincenzo P. and Foderaro, Michele and Fabris, Francesco and Bernardo, Marco},
  title     = {CryptoEntropy: Datasets for Economic Efficiency Analysis},
  year      = {2025},
  publisher = {Zenodo},
  version   = {v3},
  doi       = {10.5281/zenodo.15743397},
  url       = {https://doi.org/10.5281/zenodo.15743397}
}
```

```bibtex
@inproceedings{diperna_entropy_2025,
  author    = {Di Perna, Vincenzo P. and Foderaro, Michele and Fabris, Francesco and Bernardo, Marco},
  title     = {An Entropy-Based Approach to Evaluating the Economic Efficiency of Cryptocurrencies},
  booktitle = {Proceedings of the 7th Distributed Ledger Technology Workshop (DLT2025)},
  year      = {2025},
  series    = {CEUR Workshop Proceedings},
  volume    = {4105},
  url       = {https://ceur-ws.org/Vol-4105/paper09.pdf}
}
```
