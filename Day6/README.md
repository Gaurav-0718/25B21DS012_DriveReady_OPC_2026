# Day 6 — Stateful Bakery Workflow with LangGraph

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gaurav-0718/25B21DS012_DriveReady_OPC_2026/blob/HEAD/Day6/task%20(5).ipynb)

Day 6 presents the complete application: a stateful Sweet Crumbs cart and order workflow built with LangGraph and Pydantic.

## What you will learn

- Define typed workflow state
- Validate intent and quantities
- Route requests between graph nodes
- Maintain a cart across turns
- Enforce a 24-hour notice requirement
- Record checkout requests for owner review

## Supported actions

| Action | Example | Result |
|---|---|---|
| Enquiry | `What cakes do you have?` | Menu and policy reply |
| Add | `Add 2 plum cakes in 48 hours` | Adds a validated item |
| View | `View cart` | Shows cart and total |
| Clear | `CLEAR CART` | Removes all items |
| Checkout | `CONFIRM ORDER` | Records a pending order |

[Open `task (5).ipynb`](./task%20(5).ipynb)

[← Back to repository overview](../README.md)
