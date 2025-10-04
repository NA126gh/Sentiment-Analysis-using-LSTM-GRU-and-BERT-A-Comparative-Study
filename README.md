
---

# Sentiment Analysis using LSTM, GRU, and BERT: A Comparative Study

## Overview

This repository contains the implementation and evaluation of three deep learning models—**LSTM**, **GRU**, and **BERT**—for sentiment analysis. The study aims to compare their **accuracy, F1-score, training efficiency, and contextual understanding** on benchmark datasets such as **IMDB Movie Reviews** and **Twitter Sentiment140**.

## Features

* Preprocessing pipeline for textual data: lowercasing, punctuation removal, tokenization, padding, and embedding generation.
* Implementation of LSTM, GRU, and BERT models.
* Training and evaluation with metrics like **accuracy**, **F1-score**, and **training time**.
* Visualization of results including **confusion matrices**, **training/validation loss curves**, and **BERT attention maps**.
* Comprehensive comparison and analysis of model performance and trade-offs.

## Dataset

* **IMDB Movie Reviews:** Large dataset for binary sentiment classification.
* **Sentiment140 (Twitter):** Dataset of tweets labeled with positive, negative, and neutral sentiment.

*Datasets can be downloaded from their respective sources. Preprocessing scripts are included.*

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/sentiment-analysis-comparative.git
   cd sentiment-analysis-comparative
   ```
2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate      # Windows
   ```
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Data Preprocessing:**

   ```bash
   python preprocessing.py
   ```
2. **Train Models:**

   * **LSTM:** `python train_lstm.py`
   * **GRU:** `python train_gru.py`
   * **BERT:** `python train_bert.py`
3. **Evaluate and Visualize Results:**

   ```bash
   python evaluate.py
   python visualize.py
   ```

## Results

* Accuracy, F1-score, and training time comparison of all models.
* Confusion matrices, learning curves, and attention maps for analysis.
* Insights into trade-offs between predictive performance and computational cost.

## Future Work

* Explore **DistilBERT** or other lightweight transformers for faster training.
* Domain-specific pre-training for specialized datasets.
* Multilingual sentiment analysis and ensemble modeling.

## References

1. Hochreiter, S., & Schmidhuber, J. (1997). *Long Short-Term Memory*. Neural Computation, 9(8), 1735–1780.
2. Cho, K., et al. (2014). *Learning Phrase Representations using RNN Encoder-Decoder*. EMNLP.
3. Devlin, J., et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. NAACL.
4. Pennington, J., et al. (2014). *GloVe: Global Vectors for Word Representation*. EMNLP.
5. Maas, A. L., et al. (2011). *Learning Word Vectors for Sentiment Analysis*. ACL.


---


