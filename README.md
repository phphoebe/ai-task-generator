# AI Task Generator

A Streamlit web app that transforms any goal into actionable, time-bound tasks using the OpenAI Agents SDK.

## Setup

This project uses [uv](https://docs.astral.sh/uv/) for package management. Dependencies are already configured in `pyproject.toml`.

## Run the App

```bash
uv run streamlit run app.py
```

The app will open at http://localhost:8501

## Configuration

The OpenAI API key is stored in `.env`:

```
OPENAI_API_KEY=your_openai_api_key_here
```

## Sample Goals to Try

- "Learn Python programming in 3 months"
- "Start a podcast about entrepreneurship"
- "Build a personal website"
- "Create a morning routine for productivity"
- "Launch a YouTube channel"
