# Experimental Methodology and Deviations

## Base model
DistilBERT base uncased:
distilbert/distilbert-base-uncased

Pinned revision:
12040accade4e8a0f71eabdb258fecc2e7e948be

## Datasets
AG News and Amazon Polarity.

Training used 1,000 examples per dataset.
Validation used 200 examples per dataset.
Official test sets were kept untouched during training and selection.

AG News training and validation samples were stratified.
Amazon Polarity training and validation samples were randomly selected.

## Training
- Seed: 42
- Maximum sequence length: 128
- Epochs: 5
- Batch size: 16
- Optimizer: AdamW
- Learning rate: 5e-4
- Weight decay: 0
- Precision: FP32
- Model selection: validation Macro-F1

The paper does not fully specify the validation construction and learning-rate scheduling protocol. The validation split and constant learning rate are reconstruction decisions.

## PEFT configurations

LoRA:
- Target modules: q_lin and v_lin
- Rank: 8
- Alpha: 16
- Dropout: 0

IA3:
- Key and value projections only.
- This configuration matches the reported parameter counts.
- The paper's prose also describes feed-forward scaling. This discrepancy is documented rather than silently reconciled.

LayerNorm + classifier:
- All Transformer LayerNorm parameters and the classification head are trainable.
- This is the paper-described selective-tuning baseline labelled ReFT.
- It is not genuine representation-level ReFT.

## Reproducibility
All eight original experiments were retrained from a clean output directory.
All 1,630,400 model-example predictions matched the original saved predictions exactly.

The result demonstrates exact run-to-run agreement under the tested software, hardware, model revision and seed. It does not establish cross-seed variability or general reproducibility across different hardware/software environments.

See the results and audit directories for quantitative evidence.
