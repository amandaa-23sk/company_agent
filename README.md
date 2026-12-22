# SwiftShip Company Agent

A multi-tool AI assistant for **SwiftShip** (a logistics and delivery company) that combines:

1. **Internal Knowledge Base (RAG)** — Chroma vector store over `SwiftShip.pdf` (company operations manual, policies, departments, and procedures).
2. **Competitor Intelligence** — Live web search via **Tavily** for carrier comparisons and market benchmarks.
3. **Operational Mock Database** — Read-only SQL querying and schema inspection on **PostgreSQL** (`SwiftShip_DB`).
4. **Conversation Memory** — **LangGraph** `MemorySaver` checkpointer for natural multi-turn follow-up questions per `thread_id`.
5. **Local Report Generation (MCP)** — Official **Model Context Protocol** filesystem server (`@modelcontextprotocol/server-filesystem`) restricted strictly to `reports/`, exposing only 4 essential tools (`write_file`, `append_file`, `read_text_file`, `list_directory`) to keep LLM token usage low.

---

## Architecture

```mermaid
flowchart LR
    U["User (Jupyter Notebook)"] --> A["LangGraph ReAct Agent + MemorySaver"]
    A --> LLM["LLM (Groq openai/gpt-oss-120b)"]
    A --> RAG["swiftship_knowledge_base (Chroma + SwiftShip.pdf)"]
    A --> WEB["competitor_search (Tavily)"]
    A --> DB["get_database_schema / query_swiftship_db (PostgreSQL)"]
    A --> MCP["Local MCP Filesystem (reports/ only)"]
```

---

## Project Structure

```text
company_agent/
├── agent_test.ipynb      # Main notebook: LangGraph + MemorySaver + Groq + MCP Filesystem
├── agent.ipynb           # Classic LangChain 0.3.x AgentExecutor version (OpenAI, no LangGraph)
├── SwiftShip.pdf         # Internal Operations Manual indexed into Chroma
├── reports/              # Output folder (sole allowed directory for the MCP server)
│   └── warehouse_comparison.md
├── chroma_db_local/      # Local persisted Chroma vector DB (auto-generated, gitignored)
├── requirements.txt      # Python dependencies
├── .env                  # API keys & DB credentials (gitignored — create locally)
├── .gitignore
└── README.md
```

---

## Prerequisites

- **Python** `3.10+`
- **Node.js** `>= 24` and `npx` (required to run `@modelcontextprotocol/server-filesystem` locally via `stdio`)
- **PostgreSQL** running locally (default `localhost:5432`)
- **API Keys:**
  - `GROQ_API_KEY` (used in `agent_test.ipynb`)
  - `TAVILY_API_KEY` (used for competitor web search)
  - `OPENAI_API_KEY` (only required if running `agent.ipynb` with OpenAI LLM/embeddings)

---

## Step-by-Step Setup

### 1. Clone the repository
```bash
git clone https://github.com/amandaa-23sk/company_agent.git
cd company_agent
```

### 2. Create and activate a virtual environment
**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

### 3. Install Python dependencies
```bash
pip install -r requirements.txt
```

Key installed packages:
- `langchain<1.0.0`, `langchain-core<1.0.0`, `langchain-community<1.0.0`
- `langgraph<1.0.0` (for `create_react_agent` + `MemorySaver`)
- `langchain-groq`, `langchain-openai`, `langchain-google-genai`
- `langchain-chroma`, `chromadb`, `pypdf`
- `langchain-tavily`, `tavily-python`
- `sqlalchemy`, `psycopg2-binary`, `pandas`
- `mcp>=1.3.0,<2.0.0`, `langchain-mcp-adapters>=0.1.0,<0.2.0`
- `python-dotenv`, `ipykernel`

### 4. Configure environment variables (`.env`)
Create a `.env` file in the project root with your credentials (never commit `.env`):

```env
# LLM & Web Search APIs
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENAI_API_KEY=your_openai_api_key_optional

# PostgreSQL Database Credentials
DB_USER=postgres
DB_PASSWORD=your_postgres_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=SwiftShip_DB
```

### 5. Set up the PostgreSQL Mock Database (`SwiftShip_DB`)
This project uses an e-commerce shipping dataset (**10,999 rows**) loaded into PostgreSQL as a mock operational database (`SwiftShip_DB`).

Table: **`shipments`**

| Column | Type | Description |
|---|---|---|
| `shipment_id` | `integer` | Unique shipment identifier |
| `warehouse_block` | `character varying` | Warehouse block (`A`, `B`, `C`, `D`, `F`) |
| `shipment_mode` | `character varying` | Delivery mode (e.g., Ship, Flight, Road) |
| `customer_care_calls` | `integer` | Number of customer care inquiry calls |
| `customer_rating` | `integer` | Customer rating score |
| `product_cost` | `numeric` | Cost of the shipped product |
| `prior_purchases` | `integer` | Number of prior purchases by the customer |
| `product_importance` | `character varying` | Importance tier (e.g., low, medium, high) |
| `gender` | `character varying` | Customer gender |
| `discount_offered` | `numeric` | Discount offered on the order |
| `weight_gms` | `integer` | Package weight in grams |
| `reached_on_time` | `integer` | Delivery outcome (`1` = on time, `0` = delayed) |

> **Dataset Source:** Add the link to your original CSV/Kaggle dataset here if sharing publicly.

### 6. Build the Chroma RAG Knowledge Base
Running the RAG cell in `agent_test.ipynb` automatically:
1. Loads `SwiftShip.pdf` using `PyPDFLoader`.
2. Splits the text with `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`).
3. Embeds chunks locally using Chroma's built-in ONNX model (`all-MiniLM-L6-v2`) — **no OpenAI key required**.
4. Persists the index to `./chroma_db_local` (17 chunks) and skips re-indexing on subsequent runs.

---

## Available Tools

| Tool | Source | Purpose |
|---|---|---|
| `swiftship_knowledge_base` | Chroma RAG (`SwiftShip.pdf`) | Search company policies, departments, and procedures |
| `competitor_search` | Tavily | Search the web for logistics competitors (FedEx, UPS, DHL) |
| `get_database_schema` | PostgreSQL / SQLAlchemy | Inspect tables and column definitions in `SwiftShip_DB` |
| `query_swiftship_db` | PostgreSQL / pandas | Run read-only `SELECT`/`WITH` queries (max 50 rows; writes/DDL blocked) |
| `write_file` | MCP Filesystem (`reports/`) | Create or overwrite a report file (`.md`, `.txt`, `.csv`, `.json`) |
| `append_file` | MCP Filesystem (`reports/`) | Append content to an existing report file |
| `read_text_file` | MCP Filesystem (`reports/`) | Read a saved report file from `reports/` |
| `list_directory` | MCP Filesystem (`reports/`) | List saved files inside `reports/` |

---

## Running the Notebooks

Open **`agent_test.ipynb`** in VS Code or Jupyter, select the **`.venv`** Python kernel, and run the cells in order:

1. **Section 1** — Load `.env` and verify required keys.
2. **Section 2** — Load/index `SwiftShip.pdf` into `./chroma_db_local`.
3. **Section 3** — Initialize the Tavily `competitor_search` wrapper tool.
4. **Section 4** — Connect to `SwiftShip_DB` via SQLAlchemy and define the read-only DB tools.
5. **Section 5** — Start the local MCP filesystem server (`npx -y @modelcontextprotocol/server-filesystem <path>/reports`), filter to the 4 essential tools, and build the unified LangGraph `create_react_agent` with `MemorySaver`.
6. **Section 6** — Chat naturally across separate cells using the same `config = {"configurable": {"thread_id": "swiftship-session"}}`:
   - Cell 1: *"In SwiftShip_DB, how many total shipments and what on-time delivery percentage (reached_on_time = 1) does warehouse_block A have?"*
   - Cell 2 (follow-up relying on memory): *"Now compare that with warehouse_block B using the same metrics."*
7. **Section 7 (Optional)** — Test RAG (`SwiftShip.pdf`) and Tavily competitor search.
8. **Section 8** — Generate and save a report via MCP into `reports/warehouse_comparison.md`.

> **Note:** Because MCP tools are async, `agent_test.ipynb` uses `await agent.ainvoke(...)` inside Jupyter cells.

### Alternative: `agent.ipynb`
If you want the classic LangChain `0.3.x` `AgentExecutor` implementation **without LangGraph** using OpenAI (`ChatOpenAI` + `OpenAIEmbeddings`), use `agent.ipynb` with `OPENAI_API_KEY` set in `.env`.

---

## Example Output

Running Section 8 generated [reports/warehouse_comparison.md](reports/warehouse_comparison.md) directly through the local MCP filesystem server:

| Warehouse Block | Total Shipments | On-Time Delivery % |
|---|---:|---:|
| A | 1,833 | 58.65% |
| B | 1,833 | 60.23% |

---

## Security Notes

- **Secrets:** `.env` is ignored by Git; never commit API keys or database passwords.
- **Database safety:** `query_swiftship_db` enforces read-only queries (`SELECT` / `WITH` only) and blocks write/DDL keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `CREATE`, `GRANT`, `REVOKE`).
- **Filesystem isolation:** The MCP filesystem server is scoped exclusively to `reports/` and only loads 4 non-destructive tools (`write_file`, `append_file`, `read_text_file`, `list_directory`).
