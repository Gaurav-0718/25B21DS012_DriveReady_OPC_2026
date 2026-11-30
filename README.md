# 25B21DS012 — Drive Ready OPC 2026

A six-day practical learning repository for building an AI-powered bakery assistant using Python, LLM APIs, LangChain, RAG, and LangGraph.

## Project storyline

**Sweet Crumbs Home Bakery** provides a consistent example across all notebooks:

- Plum cake: ₹500
- Six cupcakes: ₹480
- Eggless options are available
- Orders require at least 24 hours' notice
- Kakinada delivery requires owner confirmation

## Learning path

| Day | Topic | Key concepts | Notebook |
|---|---|---|---|
| [Day 1](./Day1/) | Foundations | API setup, Pydantic validation, JSON/CSV, tools | [task.ipynb](./Day1/task.ipynb) |
| [Day 2](./Day2/) | Prompt engineering | Chat templates, history, tests | [task (1).ipynb](./Day2/task%20(1).ipynb) |
| [Day 3](./Day3/) | LangChain agents | Chains, agents, prompt guards | [task (2).ipynb](./Day3/task%20(2).ipynb) |
| [Day 4](./Day4/) | Production-style chat | Compatible APIs, logging, error handling | [task (3).ipynb](./Day4/task%20(3).ipynb) |
| [Day 5](./Day5/) | Memory and RAG | TF-IDF retrieval, preferences, Gemini | [task (4).ipynb](./Day5/task%20(4).ipynb) |
| [Day 6](./Day6/) | Stateful workflows | LangGraph, cart, checkout | [task (5).ipynb](./Day6/task%20(5).ipynb) |

## Quick start

1. Open a notebook in Google Colab or Jupyter.
2. Run installation cells first.
3. Configure API credentials through environment variables or Colab Secrets.
4. Run the notebook cells sequentially.

```bash
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
GEMINI_MODEL=gemini-3.5-flash
```

> Never commit API keys or credentials to GitHub.

## Repository structure

```text
.
├── Day1/  # APIs, validation, and tools
├── Day2/  # Prompt engineering and memory
├── Day3/  # LangChain chains and agents
├── Day4/  # Error handling and chat loops
├── Day5/  # RAG and persistent memory
├── Day6/  # LangGraph checkout workflow
└── README.md
```

## Author

**Gaurav-0718**
