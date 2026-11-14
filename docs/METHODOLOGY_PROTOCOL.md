# Methodology protocol (draft to freeze before coding)

## A. Faithful reconstruction track

| Component | Target-paper description | Project handling |
|---|---|---|
| Base model | `distilbert-base-uncased` | Pin model revision at run time and record it |
| AG News | 1,000 training examples, 250 per class | Reconstruct stratified sample with seed 42; save indices |
| Amazon Polarity | 1,000 randomly sampled training examples | Random sample with seed 42; record class counts and indices |
| Test sets | Full official test split | Keep untouched for final evaluation |
| Input length | 128 tokens | `max_length=128` |
| Full fine-tuning | All model parameters trainable | Baseline |
| LoRA | `q_lin`, `v_lin`, rank 8, alpha 16 | Verify target module names against loaded DistilBERT |
| IA³ | Learned scaling vectors on key, value, FFN | Verify exact target modules and trainable count |
| Paper-labelled ReFT | Classifier head + transformer LayerNorm parameters trainable | Name in code/results: `layernorm_head` |
| Optimizer | AdamW | Record all optimizer defaults explicitly |
| Learning rate | 5e-4 | Fixed for faithful track |
| Batch size | 16 | Record any OOM-driven change |
| Epochs | 5 | Save metrics after every epoch |
| Metrics | Accuracy, macro-F1, trainable params, peak GPU memory | Also record runtime and confusion matrix |

### Sampling limitation

The paper reports seed 42 but does not publish selected row indices. Reusing seed 42 does not guarantee the same sample if the sampling library, version, ordering, or source dataset revision differs. Save the actual selected indices and dataset fingerprints. Describe this as an independent reconstruction of the sampling procedure.

### Validation ambiguity

The article's appendix mentions validation-based model selection, but the main protocol does not fully define the validation split. The project must document its chosen validation procedure before experiments. Recommended transparent choice: create a stratified validation split from the original training pool outside the selected 1,000 training examples, preserving 1,000 training examples. This is a project decision, not a confirmed reproduction of the authors' exact split.

## B. Extension track (separate from paper reproduction)

1. Genuine ReFT/LoReFT using the official PyReFT implementation, if compatible with DistilBERT sequence classification.
2. At least three independent seeds for the complete pipeline.
3. Training sample-size sweep: 100, 250, 500, 1,000 examples (define class balance explicitly).
4. Learning-rate sensitivity analysis. Do not tune on the test set.
5. Report mean, standard deviation, and confidence intervals where appropriate.

## C. Measurement protocol

- Trainable parameters: count parameters with `requires_grad=True`.
- GPU memory: reset CUDA peak stats immediately before training; report peak allocated and peak reserved memory. Keep the measurement boundary identical for all methods.
- Runtime: record training wall-clock time separately from data loading and evaluation.
- Evaluation: compute accuracy and macro-F1 on the same untouched test split.
- Save predictions to permit paired error analysis.

## D. Required run metadata

Python version, package versions, Transformers version, PEFT version, PyTorch version, CUDA version, GPU model, dataset revision/fingerprint, model revision, seed, timestamp, configuration, checkpoint path, metrics, and warnings.

## E. Do not claim

- Do not claim exact replication of the authors' sample rows.
- Do not call LayerNorm + classifier tuning genuine ReFT.
- Do not generalize from two datasets and one backbone to all low-resource NLP.
- Do not claim the paper's reported results have been reproduced until independently measured results exist.
