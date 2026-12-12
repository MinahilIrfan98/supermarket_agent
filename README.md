# Campus Mart Assistant (Lab 2)

**Name:** Minahil
**Class:** HCCDA-AI Batch 2

A small AI agent for Campus Mart supermarket. It answers:

- **Store-policy questions** with RAG over `data/store_policy.txt` (`search_policy` tool).
- **Stock and price questions** with an MCP tool (`check_stock`) served by `stock_server.py`.
- Anything else with: *I don't know. Please ask at the customer counter.*

## Files

| File | What it does |
| --- | --- |
| `agent.py` | Splits the policy into 300-character chunks (50 overlap), embeds them in an in-memory vector store, defines `search_policy`, starts the MCP server, builds the agent with both tools and runs the 5 test questions. |
| `stock_server.py` | FastMCP server with `check_stock(item)`, returning size, stock status, quantity and price in Rs. |
| `data/store_policy.txt` | The store policy (RAG source, unchanged). |
| `screenshots/` | Output of the 5 test questions. |
| `LAB_INSTRUCTIONS.txt` | Lab steps and common errors. |

## Setup and run

```
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai numpy
```

This copy uses Gemini (`gemini-3.5-flash-lite` for chat, `gemini-embedding-001` for embeddings).
Set your own key as an environment variable; it is never stored in the code:

```
setx GOOGLE_API_KEY "your-key"
```

To use Ollama instead, set `CHAT_MODEL = "qwen3.5:4b"`, `EMBED_MODEL = "nomic-embed-text"` and both providers to `"ollama"` at the top of `agent.py`.

Run from inside this folder:

```
python agent.py
```

## Expected tool use

| Question | Tools |
| --- | --- |
| Can I return an opened packet of biscuits? | `search_policy` |
| Is rice in stock, and what is its price? | `check_stock` |
| My order is Rs. 2,500. Is home delivery free? | `search_policy` |
| Is milk available, and can I pay with JazzCash? | `check_stock` + `search_policy` |
| Who is the owner of Campus Mart? | none ("I don't know" reply) |

## Screenshots

See the `screenshots/` folder.

## Secrets

No API key is committed. `.gitignore` excludes `.env`, virtual environments and caches.
