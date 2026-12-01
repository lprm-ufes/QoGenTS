# QoGenTS: A Methodology for Assessing the Quality of Generative Time Series Models

[![Journal](https://img.shields.io/badge/Journal-Information%20Sciences%20(Elsevier)-blue.svg)](https://www.sciencedirect.com/journal/information-sciences)
[![License](https://img.shields.io/badge/License-[MIT%20/%20Apache%202.0]-green.svg)](LICENSE)
<!-- Opcional: adicione um badge do DOI ou Zenodo após a publicação -->
<!-- [![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.ins.2026.XXXXXX-orange.svg)](https://doi.org/...) -->

Official repository for the paper **"QoGenTS: A Methodology for Assessing the Quality of Generative Time Series Models"**, accepted for publication in ***Information Sciences*** (Elsevier).

---

## Overview

**QoGenTS** is a model-agnostic methodology designed to evaluate synthetic time series across three core dimensions: **fidelity**, **utility**, and **exposure risk** of training records. For a given statistical or deep generative model, QoGenTS samples a population of synthetic datasets, computes five established literature fidelity metrics, summarizes downstream task performance into a normalized utility score in [0,1] relative to real data, and quantifies training record exposure, providing a unified framework to uncover trade-offs and domain-specific violations that isolated metrics often miss.

---

## Repository Structure

```text
.
├── data/                   # Datasets and instructions/scripts for data acquisition
├── src/                    # Core QoGenTS evaluation pipeline, metrics, and baselines
│   ├── generators/         # Generative model wrappers / training scripts
│   ├── quality/            # Fidelity, variability, and correlation evaluators
│   ├── privacy/            # Exposure risk, MIA, and sensitivity modules
│   └── utils/              # Sampling, confidence intervals, and plotting helpers
├── experiments/            # Configuration files and experiment runners
├── results/                # Generated tables, figures, and summary logs
├── requirements.txt        # Python dependencies (or environment.yml)
└── README.md
```

---

## Datasets

> **Note:** Due to licensing, some raw datasets may not be included directly in this repository.

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/lprm-ufes/QoGenTS.git
   cd QoGenTS
   ```

2. Create and activate a virtual environment (recommended: Python `[ex.: 3.10]`):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage & Reproducibility

### 1. Generating Synthetic Datasets
Describe how to sample synthetic datasets (e.g., $S = 273$ independent draws per configuration using fixed seeds):

```bash
python -m src.generate --config experiments/[config_file].yaml --num-samples 273 --seed 42
```

### 2. Running Quality & Privacy Evaluations
Describe how to compute fidelity, correlation, exposure risk, MIA, and sensitivity metrics:

```bash
python -m src.evaluate --config experiments/[config_file].yaml --output-dir results/
```

---

## Citation

If you use **QoGenTS** or find this code and methodology helpful in your research, please cite our *Information Sciences* paper:

```bibtex
@article{Ribeiro2026QoGenTS,
  title     = {QoGenTS: A Methodology for Assessing the Quality of Generative Time Series Models},
  author    = {Ribeiro, Iran F. and Brotto, Guilherme S. G. and Comarela, Giovanni and Valentim, Rodolfo V. and Drago, Idilio and de A. Rocha, Antonio A.},
  journal   = {Information Sciences},
  year      = {2026},
  publisher = {Elsevier},
  note      = {Accepted for publication}
}
```

---

## License

This project is released under the `[MIT License / Apache 2.0 License]`. See the [LICENSE](LICENSE) file for more details.

---

## Contact

For questions, issues, or reproduction inquiries, please open an issue in this repository or contact `Iran F. Ribeiro` at `[ifreitasribeiro13@gmail.com]`.
