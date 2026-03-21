# 🧠 LLM Basics (Generative AI Foundation)

## 1. What is an LLM?

- LLM (Large Language Model) generates text by **predicting the next token**
- Trained on massive text data (internet, books, code, etc.)
- Used for chat, coding, summarization, etc.

---

## 2. Tokens

- Text is split into **tokens** (not always full words)
- Each token is assigned a **token ID**

Example:
"I love AI" → ["I", " love", " AI"]

---

## 3. Embeddings (Vectors)

- Each token ID maps to a **vector (list of numbers)**
- Embedding represents:
  - meaning of the token
  - position in **high-dimensional semantic space**

Key Idea:
- Similar meaning → vectors are close

---

## 4. Transformer (Core Engine)

- Transformer processes embeddings to understand **context**
- Uses attention mechanism:
  - words look at other words
  - decide importance

Output:
- Converts embeddings → **context-aware vectors**

---

## 5. Weights

- Weights are **learned parameters inside the model**
- They store:
  - patterns
  - relationships
  - language structure

Role:
- Decide how tokens interact
- Help build context

---

## 6. Probability

- Model predicts probability of next token

Example:
"capital of India"
→ Delhi (0.85)
→ Mumbai (0.10)

Key Points:
- Not stored
- Computed at runtime

---

## 7. Training (High-Level Flow)

Text Data
→ Tokenization
→ Token IDs
→ Embeddings
→ Transformer Processing
→ Predict Next Token
→ Compare with Correct Token
→ Calculate Error (Loss)
→ Update Weights + Embeddings
→ Repeat

Goal:
- Increase probability of correct tokens

---

## 8. Inference (User Query Flow)

User Input
→ Tokenization
→ Token IDs
→ Embeddings
→ Transformer
→ Probability Calculation
→ Generate Next Token
→ Repeat until response complete

---

## 🧠 Final Mental Model

Embedding   → Meaning  
Transformer → Context  
Weights     → Learned behavior  
Probability → Decision  

---

## 🎯 One-Line Summary

LLM converts text into vectors, uses transformer + learned weights to understand context, and generates output by predicting the most probable next token.