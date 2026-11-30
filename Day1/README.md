# Day 1 — Foundations and Structured Bakery Data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gaurav-0718/25B21DS012_DriveReady_OPC_2026/blob/HEAD/Day1/task.ipynb)

This notebook introduces API setup, Pydantic validation, structured order models, CSV/JSON persistence, and callable tools.

## What you will learn

- Configure LangChain and a Gemini-compatible API
- Validate customer orders with Pydantic
- Calculate bills and save records
- Expose Python functions as tools
- Handle validation failures and API errors

## Notebook content

- Sweet Crumbs menu and policy constants
- An `Order` model with customer, item, quantity, notice, and eggless fields
- Menu-item validation and 24-hour notice checks
- Order persistence in CSV or Google Sheets
- Menu lookup and bill-calculation tools
- Assertions for expected behavior

## Run

Open the notebook in Colab, add `GOOGLE_API_KEY` to Colab Secrets, and run all cells from top to bottom.

[Open `task.ipynb`](./task.ipynb)

[← Back to repository overview](../README.md)
