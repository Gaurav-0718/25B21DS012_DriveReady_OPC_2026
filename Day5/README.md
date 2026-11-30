# Day 5 — Memory and Retrieval-Augmented Generation

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gaurav-0718/25B21DS012_DriveReady_OPC_2026/blob/HEAD/Day5/task%20(4).ipynb)

Day 5 combines customer memory with retrieval-augmented generation (RAG). The assistant retrieves relevant bakery facts before answering.

## What you will learn

- Build a TF-IDF text index
- Retrieve facts using cosine similarity
- Ground an LLM response in context
- Keep session-specific chat history
- Store customer preferences in JSON
- Clear customer-specific memory

## Notebook content

- Menu and policy documents
- TF-IDF document index
- `retrieve(question, k)` function
- Persistent customer preferences
- Per-customer chat history
- Gemini chat model setup
- Retrieval-grounded `ask()` function
- Assertions for relevant and irrelevant queries

## RAG workflow

```text
Question → Retrieve facts → Load preference → Add history → Gemini answer
```

[Open `task (4).ipynb`](./task%20(4).ipynb)

[← Back to repository overview](../README.md)
