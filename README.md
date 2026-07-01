# Chatbot_Doc_Chat (PritGPT)

An agentic, ChatGPT-style chatbot built with **FastAPI**, **LangGraph**, and **Google Gemini**. It can hold multi-turn conversations, answer questions over documents you upload (RAG), search the live web, do quick math, and remember facts about you across sessions — all through a single streaming chat interface.

## Features

- **Streaming chat UI** — a dark, ChatGPT-inspired single-page frontend (`templates/index.html`) with a conversation sidebar, model picker, and token-by-token streaming via Server-Sent Events.
- **Agentic tool use** — powered by [LangGraph](https://www.langchain.com/langgraph), the assistant ("PritGPT") decides when to call a tool vs. answer directly:
  - `search_uploaded_documents` — Retrieval-Augmented Generation over your uploaded files.
  - `web_search` — live web search via [Tavily](https://tavily.com/).
  - `calculator` — safe evaluation of math expressions.
  - `remember_this` / `recall_memory` — long-term memory of user facts, saved per conversation thread.
- **Document upload & RAG** — upload PDF, DOCX, TXT, MD, PY, or CSV files; they're chunked and embedded into a persistent [Chroma](https://www.trychroma.com/) vector store scoped per conversation thread.
- **Multi-model support** — switch between Gemini models (`gemini-2.5-flash`, `gemini-2.5-pro`, `gemini-2.5-flash-lite`, `gemini-1.5-flash`, `gemini-1.5-pro`) from the UI.
- **Persistent conversations** — chat history and conversation metadata are stored in SQLite via SQLAlchemy; LangGraph agent state/checkpoints are stored in a separate SQLite database, so conversations survive server restarts.

## Architecture

```
Browser (templates/index.html)
        │  SSE stream
        ▼
FastAPI app (app.py)
        │
        ├── database.py   → SQLite (conversations, messages, long-term memory)
        ├── rag.py         → Chroma vector store (document chunks + Gemini embeddings)
        ├── tool.py         → LangChain tools (calculator, RAG search, web search, memory)
        └── agent.py       → LangGraph StateGraph (Gemini LLM + ToolNode + SQLite checkpointer)
```

The agent graph has two nodes — `chatbot` (calls the Gemini model) and `tools` (executes any requested tool) — connected in a loop so the model can call tools, observe results, and keep reasoning until it produces a final answer, which is streamed back to the browser token-by-token.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI, Uvicorn |
| Agent orchestration | LangGraph, LangChain |
| LLM & embeddings | Google Gemini (`langchain-google-genai`) |
| Vector store | Chroma (`langchain-chroma`) |
| Web search | Tavily (`langchain-tavily`) |
| Relational storage | SQLite via SQLAlchemy |
| Document parsing | `pypdf`, `docx2txt` |
| Frontend | Vanilla HTML/CSS/JS (Jinja2 template) |

## Project Structure

```
Chatbot_Doc_Chat/
├── app.py            # FastAPI app: routes, SSE streaming, file upload
├── agent.py           # LangGraph agent definition & model selection
├── tool.py             # LangChain tools available to the agent
├── rag.py               # Document ingestion, chunking, embedding, retrieval
├── database.py            # SQLAlchemy models & CRUD for chats/memory
├── test.py                  # Minimal script to sanity-check the agent from the CLI
├── templates/index.html       # Chat UI
├── requirements.txt             # Python dependencies
└── DockerFIle                     # Container build definition
```

At runtime the app also creates:
- `uploads/` — raw uploaded files
- `data/` — SQLite databases (`chatbot_memory.db`, `langgraph_checkpoints.sqlite`)
- `chroma_db/` — persisted vector store

## Prerequisites

- Python 3.11+
- A [Google AI Studio](https://aistudio.google.com/) API key (for Gemini chat + embeddings)
- A [Tavily](https://tavily.com/) API key (for web search)

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/preetambele/Chatbot_Doc_Chat.git
   cd Chatbot_Doc_Chat
   ```

2. **Create a virtual environment and install dependencies**
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure environment variables**

   Create a `.env` file in the project root:
   ```env
   GOOGLE_API_KEY=your_google_ai_studio_key
   TAVILY_API_KEY=your_tavily_api_key
   GOOGLE_MODEL=gemini-2.5-flash   # optional, sets the default model
   ```

4. **Run the app**
   ```bash
   python app.py
   ```
   or directly with Uvicorn:
   ```bash
   uvicorn app:app --host 0.0.0.0 --port 8080 --reload
   ```

   Then open **http://localhost:8080** in your browser.

### Running with Docker

> **Note:** The included `DockerFIle` currently has a few issues (wrong filename casing, a typo in the apt package name, a missing `COPY` destination, and a typo in the `uvicorn` command) that will need fixing before it builds successfully. Once corrected, a typical flow looks like:
> ```bash
> docker build -t chatbot-doc-chat -f DockerFIle .
> docker run -p 8080:8080 --env-file .env chatbot-doc-chat
> ```

## Usage

1. Start a new chat from the sidebar, or continue an existing conversation.
2. Pick a Gemini model from the dropdown in the top bar.
3. Upload a document (PDF, DOCX, TXT, MD, PY, or CSV) to ground answers in its content — the agent will automatically use it when your question relates to the uploaded file.
4. Ask questions naturally. The agent decides on its own whether to:
   - answer directly,
   - search the uploaded document(s),
   - search the live web (for anything time-sensitive), or
   - do a calculation.
5. Ask it to "remember" something, and recall it later in the same conversation thread.

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Serves the chat UI |
| `GET` | `/conversations` | Lists all saved conversation threads |
| `GET` | `/history/{thread_id}` | Returns full message history for a thread |
| `POST` | `/upload` | Uploads a document and indexes it into the vector store for a given `thread_id` |
| `POST` | `/chat/stream` | Streams the agent's response for a message via Server-Sent Events |

## Known Issues

- `DockerFIle` has typos (`build-essentail`, `uvicron`, missing `-` before `upgrade`) and an incomplete `COPY` instruction — it will not build as-is.
- There is no `.env.example` in the repo; you'll need to create your own `.env` following the [Setup](#setup) section.
- No automated test suite — `test.py` is a manual smoke-test script, not a pytest suite.
- No `LICENSE` file is currently included.

## Contributing

Issues and pull requests are welcome. If you spot a bug (e.g. one of the items above), feel free to open a PR.
