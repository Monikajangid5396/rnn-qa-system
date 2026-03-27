# PyTorch RNN-Based Question Answering System

## Overview

This project implements a question answering system using a Recurrent Neural Network (RNN) in PyTorch.
The model processes natural language questions and predicts relevant answers based on learned patterns from the training data.

The goal of this project is to demonstrate how sequential models can be applied to basic NLP tasks such as question understanding and response generation.

---

## Features

* Text preprocessing and tokenization
* Conversion of text to numerical sequences
* RNN-based model for sequence learning
* Training and inference pipeline
* Simple question-answer interaction

---

## Tech Stack

* Python
* PyTorch
* Google Colab

---

## Workflow

1. Input question is cleaned and tokenized
2. Tokens are converted into numerical indices
3. Sequence is passed through the RNN model
4. Model generates output based on learned patterns

---

## How to Run

1. Open the notebook in Google Colab
2. Run all cells in sequence
3. Modify or input custom questions for testing

---

## Example

Q: What is machine learning?
A: Machine learning is a method of data analysis that enables systems to learn from data.

---

## Limitations

* Works on limited dataset
* Basic RNN may struggle with long-term dependencies
* Not optimized for large-scale production use

---

## Future Improvements

* Replace RNN with LSTM/GRU
* Use pretrained embeddings
* Improve dataset size and quality
* Add evaluation metrics

---

## Author

Monika Jangid
