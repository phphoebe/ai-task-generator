# AI Task Generator

A Streamlit web app that transforms any goal into actionable, time-bound tasks using **local open-source LLMs** (Ollama) via the OpenAI Agents SDK. No API keys required — runs entirely on your machine.

## Demo

[Screenshot of the app in action](screenshots/demo-screenshot.png) — generating a task plan for renewing a dbt Certified Developer certificate.

## Prerequisites

1. **Ollama** installed and running. See [OLLAMA-INSTALLATION-AND-VERIFICATION.md](../OLLAMA-INSTALLATION-AND-VERIFICATION.md) in the parent folder for setup steps.

2. **A model pulled** — e.g. `ollama pull llama3.2:3b`

## Setup

This project uses [uv](https://docs.astral.sh/uv/) for package management. Dependencies are configured in `pyproject.toml`.

```bash
uv sync
```

## Run the App

```bash
uv run streamlit run app.py
```

The app will open at http://localhost:8501

## Configuration

**Model:** The app uses `llama3.2:3b` by default. To change, edit the `model` parameter in `app.py`:

```python
model=LitellmModel(model="ollama_chat/llama3.2:3b"),  # or ollama_chat/llama3.2, ollama_chat/mistral, etc.
```

## Sample Goals to Try

- "Learn Web3 fundamentals and data analytics/engineering in blockchain"
- "Build a local AI-powered PKM system with Obsidian"
- "Launch a cross-border e-commerce store in 6 months"
