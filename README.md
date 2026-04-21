# AI Mentor Tokenizer System

## 📌 Overview
This project builds a custom tokenizer for academic text using SentencePiece (BPE). It converts raw text data into numerical token IDs, which are used as input for training NLP models.

---

## 🚀 Features
- Combines multiple raw text files into one dataset
- Trains a BPE (Byte Pair Encoding) tokenizer
- Generates vocabulary and tokenizer model
- Converts text into tokenized numerical format

---

## 🛠️ Tech Stack
- Python
- SentencePiece
- NumPy

---

## 📂 Project Structure
AI_Mentor_Tokenizer_System/
│
├── data/
│ ├── raw/
│ │ └── academic_explanations.txt
│ └── tokenizer/
│ ├── mentor_tokenizer.model
│ ├── mentor_tokenizer.vocab
│ └── tokenized_dataset.txt
│
├── train_tokenizer.py
├── combined_corpus.txt
└── README.md

---

## ⚙️ How to Run

1. Install dependencies:
pip install sentencepiece

2. Run the project:
python train_tokenizer.py

---

## 📊 Output
- Tokenizer Model: `mentor_tokenizer.model`
- Vocabulary File: `mentor_tokenizer.vocab`
- Tokenized Dataset: `tokenized_dataset.txt`


Sample tokenized output:
1405 116 494 836 4262 980 395 447 424 59 352 576 5956

1730 669 30 836 2489 336 2435 1781 5972 284 5972 59 2585 169 406 5956

937 902 240 1773 4087 779 64 406 433 182 1432 3906 5956

---

## 🧠 Concept Used
- Tokenization
- Byte Pair Encoding (BPE)
- NLP preprocessing for LLMs

---

## 🎯 Future Improvements
- Train full language model using tokens
- Add UI for input text tokenization
- Integrate with chatbot system

---

## 👨‍💻 Pranav R Nair