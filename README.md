# PEFT for Low-Resource Text Classification: Reproduction

A reproducible, resource-constrained study of the 2025 Frontiers in Big Data paper:

> Nwaiwu, S. N. S. (2025). *Parameter-efficient fine-tuning for low-resource text classification: a comparative study of LoRA, IA³, and ReFT*. Frontiers in Big Data, 8, 1677331. https://doi.org/10.3389/fdata.2025.1677331

## Research objective

Reconstruct the paper's comparison of full fine-tuning, LoRA, IA³, and the method described by the authors as ReFT on AG News and Amazon Polarity using DistilBERT. Then run clearly separated extensions, including genuine representation-level ReFT/LoReFT.

## Important terminology and replication caveat

The target article describes its "ReFT" implementation as training the classification head and LayerNorm parameters while freezing the remaining DistilBERT parameters. That is not the representation-intervention method defined in the original ReFT work. In this repository, the faithful reconstruction is therefore named **LayerNorm + classifier tuning (paper-labelled ReFT)**. Genuine ReFT/LoReFT is a separate extension and must not be mixed into the reproduction results.

The article does not provide the exact sampled row indices, code, package lockfile, or a sufficiently detailed validation protocol. Therefore, this project is a **transparent close reproduction**, not a claim of exact replication. All reconstructed choices and generated sample indices must be saved.

## Primary datasets

- AG News: https://huggingface.co/datasets/fancyzhx/ag_news
- Amazon Polarity: https://huggingface.co/datasets/fancyzhx/amazon_polarity

Load with Hugging Face Datasets:
```python
from datasets import load_dataset
ag_news = load_dataset("fancyzhx/ag_news")
amazon = load_dataset("fancyzhx/amazon_polarity")
```

Do not upload the full datasets to this Git repository. Store only scripts, metadata, sample indices, and hashes where licensing and privacy permit.

## Core paper library

See [`docs/READING_LIST.md`](docs/READING_LIST.md).

## Project status

- [x] Target-paper methodological audit completed before coding
- [ ] Protocol and ambiguity decisions frozen
- [ ] Dataset inspection and sample-index export
- [ ] Full fine-tuning baseline
- [ ] LoRA
- [ ] IA³
- [ ] LayerNorm + classifier tuning (paper-labelled ReFT)
- [ ] Faithful comparison complete
- [ ] Genuine ReFT/LoReFT extension
- [ ] Multi-seed and sample-size experiments
- [ ] Final report and release

## Suggested execution environment

Google Colab Free. GPU allocation is not guaranteed. The notebooks must save checkpoints and logs to Google Drive so runs can resume after runtime disconnection.

## Repository layout

```text
.
├── configs/
├── data/
│   └── README.md
├── docs/
├── notebooks/
├── results/
│   ├── figures/
│   └── experiment_logs/
├── src/
│   ├── data/
│   ├── evaluation/
│   ├── models/
│   └── training/
├── tests/
├── .gitignore
├── CITATION.cff
├── LICENSE
├── requirements.txt
└── README.md
```

## Reproducibility rules

1. Never inspect or tune against the official test split.
2. Save selected training row IDs/indices and their labels.
3. Record package versions, Python version, GPU model, CUDA version, and run timestamp.
4. Report accuracy and macro-F1; also report trainable parameter count, peak allocated/reserved GPU memory, and wall-clock time.
5. Report every seed. Do not report only the best seed.
6. Keep faithful reproduction and extension results in separate tables.
7. Never label LayerNorm-only tuning as genuine ReFT.

## Getting started

1. Read `docs/READING_LIST.md`.
2. Read `docs/METHODOLOGY_PROTOCOL.md` and resolve its open decisions.
3. Open `notebooks/00_environment_and_data_audit.ipynb` in Colab (create the notebook from the corresponding `.py` script or add notebooks during implementation).
4. Install dependencies from `requirements.txt`, then record the actual runtime environment.
