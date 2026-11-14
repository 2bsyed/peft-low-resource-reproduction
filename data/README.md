# Data acquisition

Download/load the original public datasets through Hugging Face Datasets. Do not commit dataset files or model checkpoints to Git.

## AG News

- Dataset page: https://huggingface.co/datasets/fancyzhx/ag_news
- Dataset ID: `fancyzhx/ag_news`
- Task: four-class topic classification.
- Target-paper sample: 1,000 training rows, stratified at 250 per class.
- Keep the official test split unchanged.

## Amazon Polarity

- Dataset page: https://huggingface.co/datasets/fancyzhx/amazon_polarity
- Dataset ID: `fancyzhx/amazon_polarity`
- Task: binary sentiment classification.
- Target-paper sample: 1,000 randomly selected training rows, seed 42.
- Record the class counts of the selected sample. Do not assume it is balanced unless verified.
- Keep the official test split unchanged.

## Data integrity record

For every run, save:
- dataset ID and revision/fingerprint
- split names and row counts
- label distribution
- sampling seed and selected row indices
- preprocessing configuration
- SHA-256 hashes for exported sample-index files

Never select examples from the test split for training or validation.
