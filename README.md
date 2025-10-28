# Building-predictive-keyword-model-using-pytorch

# Predicted Next Word Using PyTorch

## Overview
This project demonstrates how to build a **Next Word Prediction Model** using **PyTorch**, a popular deep learning framework.  
The goal is to predict the most probable next word in a sentence based on prior context — a core concept in **language modeling** and **Natural Language Processing (NLP)**.

This notebook walks through data preprocessing, model training, and evaluation of a neural language model built from scratch.

---

## Objectives
- Build a **Neural Network Language Model (NNLM)** using PyTorch  
- Train the model on a text corpus to learn contextual relationships between words  
- Generate predictions for the next likely word in a sequence  
- Visualize training progress and evaluate performance  

---

## Technologies Used
| Category | Tools |
|-----------|-------|
| **Language** | Python 3.8+ |
| **Framework** | PyTorch |
| **Libraries** | Nltk, torch|
| **NLP Tools** | TorchText / Tokenizer utilities |
| **Environment** | Google Colab |

---

## 🧩 Project Workflow

### 1. **Data Preparation**
- Load a text dataset and clean it (lowercasing etc.)  
- Tokenize text into words  
- Build vocabulary and map each word to a numerical index  
- Generate training sequences of the form:

### 2. **Model Architecture**
A simple feedforward neural network was designed with:
- **Embedding Layer** — converts words into dense vectors  
- **Hidden Layer** — learns contextual patterns  
- **Output Layer** — predicts the probability of each word in the vocabulary  

### 3. **Training**
- Use **CrossEntropyLoss** as the loss function  
- Optimize with **Adam Optimizer**  
- Train for several epochs while monitoring loss decrease  

### 4. **Evaluation**
- Generate next-word predictions for unseen sequences  

Training Loss over epochs:
+-----------------------------+
|      Training Loss vs Epoch |
+-----------------------------+
| Epoch | Loss                |
| 1     | 33449.6801          |
| 2     | 32567.5492          |
| 3     | 33435.2101          |
| 4     | 34663.9070          |
| 5     | 34663.9070          |
| 6     | 34547.323           |
| 7     | 35067.6970          |
| 8     | 35965.1637          |
| 9     | 35667.2367          |
|10     | 35542.0538          |
+-----------------------------+

| **Input Sentence (Prefix)** | **Predicted Next Words** |
| --------------------------- | ------------------------ |
| So, are we really at        | the, ,, once             |
| He said that he would       | be, say, you             |
| The game is, my             | should, business, father |
| It was a dark and           | i, ,, a                  |
