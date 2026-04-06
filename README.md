# 🧠 NLP Assignment 5: Token Classification using BERT (POS Tagging & Chunking)

## 📌 Overview
This project demonstrates **Token Classification using Transformer Models**.  
We fine-tune a pre-trained **DistilBERT model** to perform:

- ✅ Part-of-Speech (POS) Tagging  
- ✅ Chunking (Phrase Detection)

The project covers the complete NLP pipeline from preprocessing to evaluation.

---

## 🎯 Objective
- Understand token classification using transformers  
- Perform sequence labeling tasks (POS tagging & chunking)  
- Handle subword tokenization and label alignment  
- Evaluate model performance using sequence metrics  

---

## 🛠️ Tech Stack
- Python 🐍  
- Hugging Face Transformers 🤗  
- PyTorch 🔥  
- Datasets Library 📚  
- SeqEval 📊  

---

## 📂 Dataset
We used the **CoNLL-2003 dataset**, which contains:
- Tokenized sentences  
- Named Entity tags  
- POS tags  
- Chunk tags (used in this project)

### Example:
Sentence: John works at Google
Chunk Tags: B-NP, B-VP, B-PP, B-NP


---

## 🔄 Pipeline
Raw Data
↓
Tokenization
↓
Label Alignment (-100 masking)
↓
Model Training (DistilBERT)
↓
Evaluation (Precision, Recall, F1)
↓
Inference


---

## ⚙️ Implementation Steps

### 1️⃣ Data Preprocessing
- Tokenized sentences using BERT tokenizer  
- Used `is_split_into_words=True`  
- Handled subword tokens using `-100` masking  

### 2️⃣ Model
- Used `DistilBERT` for token classification  
- Adjusted output layer for correct number of labels  

### 3️⃣ Training
- Optimizer: AdamW  
- Learning Rate: 2e-5  
- Epochs: 3  
- Batch Size: 8  

### 4️⃣ Evaluation
- Used `seqeval` metric  
- Measured:
  - Precision  
  - Recall  
  - F1-score  

---

## 📊 Results
The model successfully learned to:
- Identify phrase structures (NP, VP, PP)  
- Perform token-level classification  


Input: John works at Google in California

Output:
John → B-NP
works → B-VP
at → B-PP
Google → B-NP
in → B-PP
California → B-NP


## 🎉 Conclusion
This project demonstrates how powerful transformer models are for sequence labeling tasks like POS tagging and chunking. It highlights the importance of preprocessing, label alignment, and evaluation in NLP pipelines.
