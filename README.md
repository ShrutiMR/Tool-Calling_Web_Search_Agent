# Chainlit Web Search Agent

A conversational web search agent built with Chainlit, LangChain, Ollama, and DuckDuckGo. The agent answers general questions directly and uses web search only when it needs current or factual information.

## Features

- Local language model inference through Ollama
- Web search with DuckDuckGo
- Streaming responses in a Chainlit chat interface
- Visible tool calls and search results
- Conversation history maintained for each chat session

## Project Structure

```text
project_3/
├── app.py                  # Chainlit application and agent logic
├── requirements.txt        # Python dependencies
├── environment.yaml        # Conda environment dependencies
├── chainlit.md             # Chainlit welcome screen
├── .chainlit/config.toml   # Chainlit configuration
└── assets/                 # Project images
```

## Prerequisites

- Python 3.11
- [Ollama](https://ollama.com/)
- An internet connection for web searches

Install the Ollama model used by the application:

```bash
ollama pull llama3.2:3b
```

## Installation

### Option 1: Python virtual environment

```bash
uv venv .venv --python 3.11 && source .venv/bin/activate
uv pip install -r requirements.txt
```

## Running the Application

Start Ollama, then run:

```bash
ollama serve
```

In another terminal, start Chainlit:

```bash
chainlit run app.py
```

Open the URL printed by Chainlit, typically `http://localhost:8000`.

To enable automatic reloading while developing:

```bash
chainlit run app.py --watch
```

## How It Works

1. Chainlit receives a message from the user.
2. The message is added to the session conversation history.
3. The LangChain agent sends the conversation to `llama3.2:3b` through Ollama.
4. When needed, the agent calls `search_web`, which uses DuckDuckGo to return up to five results.
5. Chainlit streams tool activity and the final response back to the UI.

## Configuration

The application currently uses:

- Ollama model: `llama3.2:3b`
- Ollama temperature: `0`
- Maximum search results: `5`
- Chat UI configuration: `.chainlit/config.toml`

Do not commit API keys or other secrets to source control. Store sensitive values in environment variables or an untracked `.env` file and add `.env` to `.gitignore`.
