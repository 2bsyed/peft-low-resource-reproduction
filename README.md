# PEFT for Low-Resource Text Classification: Independent Reproduction

Independent reproduction of the 2025 Frontiers in Big Data study comparing full fine-tuning, LoRA, IA3 and the paper-described LayerNorm selective-tuning method on AG News and Amazon Polarity.

**Author:** Syed Abrar Fiaz  
**Affiliation:** Independent Researcher, Khulna, Bangladesh  
**ORCID:** https://orcid.org/0009-0001-2231-3484  
**Contact:** abrarfiaz12@gmail.com

## Reference paper

Nwaiwu, S. N. S. (2025). *Parameter-efficient fine-tuning for low-resource text classification: a comparative study of LoRA, IA3, and ReFT*. Frontiers in Big Data, 8, 1677331.

https://doi.org/10.3389/fdata.2025.1677331

## Project status

The manuscript is a separate research output and is not represented as a peer-reviewed publication by this software archive.

The v1.0.0 software release is archived on Zenodo with a version-specific DOI: [10.5281/zenodo.25154272](https://doi.org/10.5281/zenodo.25154272). This DOI identifies the software release, not the research manuscript.

## Main results

| Dataset | Method | Accuracy | Macro-F1 |
|---|---|---:|---:|
| AG News | Full fine-tuning | 0.777500 | 0.772228 |
| AG News | LoRA | 0.897368 | 0.897057 |
| AG News | IA3 | 0.872368 | 0.873324 |
| AG News | LayerNorm + classifier | 0.888816 | 0.888785 |
| Amazon Polarity | Full fine-tuning | 0.628552 | 0.577046 |
| Amazon Polarity | LoRA | 0.908508 | 0.908507 |
| Amazon Polarity | IA3 | 0.871865 | 0.871858 |
| Amazon Polarity | LayerNorm + classifier | 0.882765 | 0.882676 |

## Cite this software release

Fiaz, S. A. (2026). *PEFT for Low-Resource Text Classification: Independent Reproduction* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25154272

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25154272.svg)](https://doi.org/10.5281/zenodo.25154272)

## Main reproducibility result

Original and clean retraining predictions were compared on all official test examples.

- Eight model-dataset combinations
- 1,630,400 model-example predictions compared
- 100% prediction agreement
- Zero prediction disagreements
- Final artifact audit: 175 checks passed, zero failed

This demonstrates exact agreement under the same tested environment, seed and model revision. It does not measure variation across independent random seeds.

## Important methodological distinctions

1. The IA3 implementation uses key/value scaling only. This matches the paper's reported parameter counts, while the paper's prose also describes feed-forward scaling.
2. The method labelled ReFT in the target paper is reconstructed as LayerNorm plus classifier tuning. This is not genuine representation-level ReFT.
3. The paper does not fully specify its validation-set construction. This reproduction uses 200 held-out validation examples per dataset.
4. Full fine-tuning results differ substantially from the paper's reported values. These discrepancies are retained and discussed rather than tuned away.

See `docs/METHODOLOGY_AND_DEVIATIONS.md`.

## Repository structure

```text
.
├── notebooks/
│   ├── 01_peft_reproduction.ipynb
│   └── 02_final_reproducibility_audit.ipynb
├── configs/
│   ├── experiment_config.json
│   └── sampling_manifest.json
├── results/
│   ├── original_test_metrics.csv
│   ├── clean_test_metrics.csv
│   ├── paper_comparison.csv
│   ├── paired_model_comparisons.csv
│   ├── bootstrap_model_metrics_95ci.csv
│   └── prediction_reproducibility.csv
├── audit/
├── docs/
└── environment/
```

## Datasets

- AG News: https://huggingface.co/datasets/fancyzhx/ag_news
- Amazon Polarity: https://huggingface.co/datasets/fancyzhx/amazon_polarity

Raw dataset files, tokenized caches, model checkpoints and full per-example prediction files are not included. Use the sampling manifest and notebooks to reconstruct the experiment.

## Reproduction environment

The recorded environment used Python 3.13, PyTorch 2.14.1, Transformers 5.22.1, PEFT 0.21.2, Datasets 4.8.5 and a Tesla T4 GPU.

See `environment/experiment_environment.json`.

## Funding and competing interests

Funding: Self-funded by the author. No external grant or institutional financial support was received.

Conflict of Interest: The author declares no competing interests.

## License

Code is released under the MIT License. Dataset terms remain those of their respective providers.
