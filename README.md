# Enhanced-Medical-Text-Classification

Fine-tunes and compares transformer models (RoBERTa, BioClinicalGPT, ERNIE-Health, BERT-base, BioBERT, ClinicalBERT, BlueBERT, SciBERT) for multi-class classification of medical text, and measures whether **dictionary-based text augmentation** improves accuracy and F1-score.

The augmentation strategy tags domain terms in the raw text with special entity tokens (e.g. `<DISEASE>`, `<SYMPTOM>`, `<ANATOMY>`) drawn from a curated medical dictionary before tokenization, injecting explicit domain knowledge into otherwise general-purpose transformer models.

## Contents

- `bert.ipynb` — the full experiment notebook: data preprocessing, per-model fine-tuning, dictionary augmentation, the balanced 5-model comparison sweep, `.docx` write-up generation, and results visualization. Each code cell has a short markdown description above it explaining what it does.
- `bert/` — exported result figures from the notebook (see below).

## Results

**Class distribution.** The source dataset (`mtsamples.csv`) is filtered to categories with ≥50 samples, general/catch-all categories are dropped, and Neurology/Neurosurgery are merged before the top categories are used for training.

![Distribution of medical specialties](bert/4.png)

**Accuracy: before vs. after dictionary augmentation.** Dictionary augmentation improves accuracy for every model tested, with the largest gain on the general-domain BERT baseline.

![Accuracy comparison before vs. after augmentation](bert/df.png)

**Accuracy improvement per model.** BERT-base-general (no domain pretraining) benefits the most from augmentation (~+4.2 points), while domain-pretrained models (BioBERT, ClinicalBERT, SciBERT) see smaller but still positive gains, consistent with augmentation compensating for missing domain knowledge.

![Accuracy improvement from dictionary augmentation](bert/33.png)

## Requirements

Installed inline in the notebook: `transformers`, `accelerate`, `datasets`, `evaluate`, `scikit-learn`, `torch`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `python-docx`. The notebook is written for Google Colab (reads training data from a mounted Google Drive path).
