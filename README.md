# Advanced AI Agent

A small, local-first Python agent built without an agent framework. It connects to an OpenAI-compatible API such as Ollama, streams responses, saves conversations on disk, and can call tools over bounded multi-step turns. Its retrieval pipeline embeds and searches local documents, then grounds answers in cited passages.

## Features

- Stateful multi-turn chat with resumable, disk-backed sessions
- Streaming responses and graceful interruption
- JSON-schema function tools, including live weather lookup and knowledge-base search
- Bounded chained tool calls with optional debug tracing
- Local document chunking, embedding, cosine-similarity search, and source citations
- ChromaDB persistence experiments alongside the JSON-backed retrieval store

## Setup

1. Install [Ollama](https://ollama.com/) and start its local server.
2. Pull a chat model that supports tool calling and the embedding model:

   ```powershell
   ollama pull llama3.2
   ollama pull nomic-embed-text
   ```

3. Create and activate a virtual environment, then install dependencies:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and adjust the model or API settings if needed.
5. Run the agent:

   ```powershell
   python simple_python_ai.py
   ```

The `.txt` files in the project root are the example knowledge base. The first RAG run creates a local `vector_store.json`; conversations are saved under `chats/`. Both, along with ChromaDB data and `.env`, are intentionally excluded from Git.

## Configuration

| Variable | Purpose |
| --- | --- |
| `BASE_URL` | OpenAI-compatible API URL (Ollama defaults to `http://localhost:11434/v1`) |
| `API_KEY` | API key expected by the endpoint; Ollama accepts a placeholder value |
| `MODEL` | Chat model name available from the endpoint |
| `EMBED_MODEL` | Embedding model name available from the endpoint |
| `CHAT_FOLDER` | Directory used for local conversation files |
| `DEBUG` | Set to `True` to print tool and retrieval traces |

`KB_FOLDER` and `VECTOR_STORE_FILE` can optionally be set to change the document and vector-store locations.
