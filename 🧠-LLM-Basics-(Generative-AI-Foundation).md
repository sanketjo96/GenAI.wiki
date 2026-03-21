# 🧠 LLM Basics (Generative AI Foundation)

---

## 1. What is an LLM?

- LLM (Large Language Model) generates text by **predicting the next token**
- Trained on massive text data (internet, books, code, etc.)
- Used for chat, coding, summarization, etc.

---

## 🧩 2. Core Components of an LLM

An LLM is made up of the following main components:

1. Tokenizer  
2. Embedding Layer  
3. Weights (Learned Parameters)  
4. Transformer (Core Engine)  
5. Output Layer (Probability Generator)  

---

## 🔤 3. Tokens & Tokenizer

- Text is split into **tokens** (not always full words)
- Each token is assigned a **token ID**

Example:
"I love AI" → ["I", " love", " AI"]

Role:
- Converts raw text → model-readable format

---

## 🧮 4. Embeddings (Vectors)

- Each token ID maps to a **vector (list of numbers)**
- Embedding represents:
  - meaning of the token
  - position in **high-dimensional semantic space**

Key Idea:
- Similar meaning → vectors are close

Role:
- Converts tokens → numerical meaning (initial/static meaning)

---

## 🧠 5. Weights (Learned Parameters)

- Weights are **learned numbers inside the model**
- Learned during training
- Stored as matrices

They capture:
- patterns
- relationships
- language structure

Role:
- Define **how embeddings should be transformed**
- Enable the model to understand relationships between tokens

---

## ⚙️ 6. Transformer (Core Engine)

- Takes embedding vectors as input
- Uses **learned weights** to process them
- Applies attention mechanism:
  - words look at other words
  - decide importance

🔴 Important:
- Transformer **applies weights to embeddings**
- It **updates embeddings into context-aware vectors**

Example:
- "capital" → becomes "capital of India" (after processing)

Role:
- Builds relationships between tokens
- Converts static meaning → **contextual meaning**

---

## 🎯 7. Output Layer & Probability

- Final context-aware vector is converted into **scores for all tokens**
- Scores are converted into **probabilities (softmax)**

Example:
"capital of India"
→ Delhi (0.85)
→ Mumbai (0.10)

Key Points:
- Not stored
- Computed at runtime

Role:
- Selects most likely next token

---

## 🔁 8. Training (High-Level Flow)

Text Data
→ Tokenization
→ Token IDs
→ Embeddings
→ Transformer (apply weights → update embeddings)
→ Generate Prediction (Probability)
→ Compare with Correct Token
→ Calculate Error (Loss)
→ Update Weights + Embeddings
→ Repeat

Goal:
- Increase probability of correct tokens

---

## 🚀 9. Inference (User Query Flow)

User Input
→ Tokenization
→ Token IDs
→ Embeddings
→ Transformer (apply weights → context-aware vectors)
→ Probability Calculation
→ Generate Next Token
→ Repeat until response complete

---

## 🧠 Final Mental Model

Tokenizer   → Break text  
Embedding   → Initial meaning  
Weights     → Learned behavior  
Transformer → Apply weights → Context  
Probability → Decision  

---

## 🎯 One-Line Summary

LLM converts text into embeddings, uses learned weights inside the transformer to transform them into context-aware representations, and generates output by predicting the most probable next token.