# Signal Algebra–Augmented LLMs for Transparent Brain–Behavior QA

This repo contains a single Jupyter Notebook implementing a **neuro‑symbolic augmentation** of a biomedical QA model (BioBERT). The notebook:
- Downloads **PubMedQA** samples (Hugging Face `pubmed_qa`) and **EEGBCI** EEG data (PhysioNet via MNE).
- Builds a **symbolic correlation matrix** from EEG, then injects **token‑level bias** during span extraction to align answers with cognitively salient terms.
- Provides **bias visualizations** and a small **ablation** comparing keyword sets.

> Paper context: Neuro‑symbolic EEG‑guided attention for interpretable biomedical QA. 

## Quickstart
```bash
# 1) Create & activate a fresh environment (optional but recommended)
python -m venv .venv && source .venv/bin/activate  # (Windows) .venv\Scripts\activate

# 2) Install deps
pip install -U pip
pip install transformers torch datasets sympy mne matplotlib pandas numpy

# 3) Launch Jupyter and run the notebook
python -m pip install jupyterlab  # if needed
jupyter lab  # or: jupyter notebook
```

Open **`Signal_Algebra_Augmented_LLMs_for_Transparent_Brain_Behavior_Question_Answering.ipynb`** and run top‑to‑bottom.
- The notebook will fetch **PubMedQA** and **EEGBCI** automatically (requires internet).
- To toggle cognitive bias sets, edit the `bias_sets` dict near the ablation cell.

## Files
- `Signal_Algebra_Augmented_LLMs_for_Transparent_Brain_Behavior_Question_Answering.ipynb` : main implementation (PubMedQA + EEG + biasing + visuals)
- `README.md` – this file

## Notes
- Current bias is keyword‑based; **mapping from EEG algebra → terms is manual** (see “Limitations” in the paper). You can extend it to learn a mapping.
- CPU is fine; GPU speeds things up for larger batches.

## Citation (example)
If you use this code, please cite the associated work:
```
Sohn, H. Y., Mishra, S., & Bijalwan, V. (ICTA, 2025).
Signal Algebra‑Augmented LLMs for Transparent Brain–Behavior QA.

```
