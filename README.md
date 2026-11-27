# CHATIFY

![alt text](image.png)

**Your Friendly Chatbot** — a multi-conversation AI chat app built with Streamlit, LangGraph and Groq.

🔗 **Live demo:** https://chatifyai.onrender.com/

---

## Features

- **Streaming responses**: replies appear token by token as the model generates them.
- **Multiple conversations**: start a new chat any time and switch between past chats from the sidebar.
- **Persistent memory**: conversation state is stored in SQLite through LangGraph's `SqliteSaver` checkpointer, so each thread keeps its full history.
- **Auto-generated chat titles**: the first message of every chat is turned into a short 2–3 word title for the sidebar.
- **Fast inference**: powered by `openai/gpt-oss-120b` on Groq.
- **Docker support**: ships with a Dockerfile for containerized deployment.

## Tech Stack

| Layer | Technology |
|---|---|
| UI | [Streamlit](https://streamlit.io/) |
| Orchestration | [LangGraph](https://langchain-ai.github.io/langgraph/) + LangChain |
| LLM | Groq (`openai/gpt-oss-120b`) via `langchain-groq` |
| Storage | SQLite (checkpoints + thread metadata) |
| Deployment | Docker, Render |

## Project Structure

```
.
├── backend.py        # LangGraph workflow, Groq model, SQLite persistence, title generation
├── frontend.py       # Streamlit UI (chat, sidebar, thread handling)
├── requirements.txt  # Python dependencies
├── DockerFile        # Container build instructions
├── .dockerignore
└── .gitignore
```

## How It Works

1. **Graph**: `backend.py` defines a single-node LangGraph (`START → chat_node → END`). The node sends the message history to the Groq model and appends the reply to the state.
2. **Threads**: every chat has a unique `thread_id` (UUID). LangGraph uses it to load and save that conversation's checkpoints.
3. **Metadata**: a `thread_metadata` table stores each thread's ID, title and creation time, which the sidebar uses to list past conversations.
4. **Titles**: on the first message of a new chat, the model is asked for a short title, which is saved with the thread.
5. **Frontend**: `frontend.py` streams the graph output with `workflow.stream(..., stream_mode="messages")` and renders it with `st.write_stream`.

## Getting Started

### Prerequisites

- Python 3.10+
- A [Groq API key](https://console.groq.com/)

### Installation

```bash
git clone <your-repo-url>
cd <your-repo-folder>

python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here

# Optional: where the SQLite database is stored (default: /tmp/gravince.db)
DB_PATH=gravince.db
```

### Run

```bash
streamlit run frontend.py
```

The app will open at http://localhost:8501.

## Deployment Notes

- The database path defaults to `/tmp/gravince.db`, which is **temporary storage** on most hosts. On Render's free tier, chat history is lost whenever the service restarts or redeploys.
- For permanent history, set `DB_PATH` to a location on a persistent disk or volume.

## Roadmap

- User authentication so each person sees only their own chats
- Delete / rename conversations
- Model selection from the UI
- Persistent database for production

