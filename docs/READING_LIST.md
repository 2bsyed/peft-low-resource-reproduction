# Reading list and direct paper links

Read in this order. Use the publisher/conference version when available; arXiv links are provided as convenient PDF access.

## 1. Target paper (read first)

Nwaiwu, S. N. S. (2025). *Parameter-efficient fine-tuning for low-resource text classification: a comparative study of LoRA, IA³, and ReFT*. Frontiers in Big Data, 8, 1677331.

- Publisher full text: https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2025.1677331/full
- Direct PDF: https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2025.1677331/pdf
- DOI: https://doi.org/10.3389/fdata.2025.1677331
- PubMed Central full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC12705377/

## 2. LoRA

Hu et al. (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. ICLR 2022.

- arXiv page: https://arxiv.org/abs/2106.09685
- Direct PDF: https://arxiv.org/pdf/2106.09685
- Official implementation: https://github.com/microsoft/LoRA

## 3. IA³

Liu et al. (2022). *Few-Shot Parameter-Efficient Fine-Tuning is Better and Cheaper than In-Context Learning*. NeurIPS 2022. Introduces IA³.

- NeurIPS paper page: https://proceedings.neurips.cc/paper_files/paper/2022/hash/0cde695b83bd186c1fd456302888454c-Abstract-Conference.html
- arXiv page: https://arxiv.org/abs/2205.05638
- Direct PDF: https://arxiv.org/pdf/2205.05638

## 4. Genuine ReFT / LoReFT

Wu et al. (2024). *ReFT: Representation Finetuning for Language Models*. NeurIPS 2024.

- NeurIPS paper page: https://proceedings.neurips.cc/paper_files/paper/2024/hash/75008a0fba53bf13b0bb3b7bff986e0e-Abstract-Conference.html
- Direct PDF: https://proceedings.neurips.cc/paper_files/paper/2024/file/75008a0fba53bf13b0bb3b7bff986e0e-Paper-Conference.pdf
- Official implementation: https://github.com/stanfordnlp/pyreft

## 5. DistilBERT

Sanh et al. (2019). *DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter*.

- arXiv page: https://arxiv.org/abs/1910.01108
- Direct PDF: https://arxiv.org/pdf/1910.01108
- Model card: https://huggingface.co/distilbert/distilbert-base-uncased

## 6. Implementation documentation (not papers)

- Hugging Face PEFT: https://huggingface.co/docs/peft/index
- PEFT IA³ guide: https://huggingface.co/docs/peft/package_reference/ia3
- PEFT LoRA guide: https://huggingface.co/docs/peft/package_reference/lora
- Hugging Face Datasets: https://huggingface.co/docs/datasets/index
- scikit-learn metrics: https://scikit-learn.org/stable/modules/model_evaluation.html

## Critical reading note

The target article's use of the term "ReFT" needs to be treated critically. Genuine ReFT learns interventions on hidden representations of a frozen base model. The target article's described implementation instead unfreezes LayerNorm parameters and the classifier head. Reproduce the described implementation under an unambiguous name, then implement genuine ReFT as a separate extension.
