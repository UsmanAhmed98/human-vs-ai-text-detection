# Human vs AI Text Detection

University NLP semester project. We train and compare six models on the **HC3 dataset** to classify text as **Human** or **AI** (ChatGPT) written.

## Models

| # | Model | Notebook |
|---|---|---|
| 1 | CNN | `notebooks/03_model_cnn.ipynb` |
| 2 | LSTM | `notebooks/04_model_lstm.ipynb` |
| 3 | BiLSTM | `notebooks/05_model_bilstm.ipynb` |
| 4 | BERT | `notebooks/06_model_bert.ipynb` |
| 5 | DistilBERT | `notebooks/07_model_distilbert.ipynb` |
| 6 | Flan-T5 | `notebooks/08_model_flan_t5.ipynb` |

## Folder layout

```
HumanVsAiText/
├── data/
│   ├── raw/             # downloaded HC3 dataset
│   └── processed/       # cleaned train/val/test CSVs
├── notebooks/           # one notebook per step
├── models/              # saved trained model weights
├── results/             # metrics CSVs and plots
├── utils/               # shared helper functions
├── requirements.txt
└── README.md
```

## Setup

```bash
# from inside HumanVsAiText/
source .venv/bin/activate
pip install -r requirements.txt
```

## Reference paper

Guo et al., 2023. *How Close is ChatGPT to Human Experts? Comparison Corpus, Evaluation, and Detection.* arXiv:2301.07597.
