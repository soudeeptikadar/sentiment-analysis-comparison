[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bkBI_jTE2vQRQmGmVWeO_cIuCJOqvMHv?usp=sharing)


https://colab.research.google.com/drive/1bkBI_jTE2vQRQmGmVWeO_cIuCJOqvMHv?usp=sharing
# Sentiment Analysis Comparison: Naive Bayes vs LSTM vs BERT

This repository contains the code and experiments for the paper:

**"A Comparative Study of Machine Learning Approaches for Sentiment
Analysis on Social Media Text: Naive Bayes, LSTM, and BERT"**

## Models Compared
- Multinomial Naive Bayes (TF-IDF)
- Long Short-Term Memory (LSTM)
- DistilBERT (Transformer)

## Datasets
- Twitter US Airline Sentiment (Kaggle)
- Stanford Sentiment Treebank SST-2 (HuggingFace)

## Results Summary

| Model       | Twitter F1 | SST-2 F1 |
|-------------|------------|----------|
| Naive Bayes | 0.6618     | 0.7939   |
| LSTM        | 0.7703     | 0.8233   |
| BERT        | 0.7642     | 0.8105   |

## Requirements
- Python 3.12
- transformers
- torch
- tensorflow
- scikit-learn
- nltk
- datasets
- pandas

## How to Run
1. Open `sentiment_analysis_comparison.ipynb` in Google Colab
2. Upload `Tweets.csv` from Kaggle
3. Run all cells in order

## Environment
All experiments were run on Google Colab with NVIDIA Tesla T4 GPU.
