# 🤖 Customer Support RAG

> **Retrieval-Augmented Generation** for answering customer support questions using your policy documents and product information — powered by LangChain, Google Gemini, and Qdrant.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [How It Works](#-how-it-works)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Knowledge Base](#-knowledge-base)
- [Usage](#-usage)
- [Example Questions](#-example-questions)
- [Updating the Knowledge Base](#-updating-the-knowledge-base)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## 📖 Overview

This project is an **AI-powered customer support assistant** that answers user questions by retrieving relevant passages from your internal policy and product documents, then generating clear, accurate answers using a large language model (Google Gemini). Instead of generic replies, the system grounds every answer in your actual refund, shipping, warranty, and product support policies.

**Why RAG?**  
Standard chatbots often hallucinate or give outdated answers. RAG combines **retrieval** (finding the right policy text) with **generation** (turning it into a natural reply), so responses stay faithful to your documentation and stay up to date when you change the knowledge base.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| **Document-grounded answers** | Every response is based on retrieved text from your knowledge base. |
| **Multiple policy domains** | Covers refunds & payments, orders & shipping, warranty & repairs, and general product support. |
| **Vector search** | Uses embeddings and a vector store (Qdrant) for fast, semantic retrieval. |
| **Google Gemini** | Uses Gemini for fluent, professional answer generation. |
| **Easy to extend** | Add new `.txt` files to `knowledge-base/` and re-run ingestion to expand coverage. |
| **Notebook-first** | Full pipeline in a Jupyter notebook for transparency and experimentation. |

---

## 🔄 How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  User Question  │────▶│  Embed & Retrieve │────▶│  Relevant Docs  │
└─────────────────┘     │  (Qdrant +        │     │  (from knowledge │
                        │   sentence-       │     │   base)          │
                        │   transformers)   │     └────────┬────────┘
                        └──────────────────┘              │
                                                           ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Final Answer   │◀────│  Generate Answer  │◀────│  Context +       │
│  to User        │     │  (Google Gemini)  │     │  User Question   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

1. **Load & chunk** — Policy and product documents in `knowledge-base/` are split into overlapping chunks.
2. **Embed & store** — Chunks are embedded with **sentence-transformers** and stored in **Qdrant**.
3. **Query** — When a user asks a question, the query is embedded and the most relevant chunks are retrieved.
4. **Generate** — **Google Gemini** receives the question plus retrieved context and produces a clear, policy-accurate answer.

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **LLM** | Google Gemini (via `langchain-google-genai`) |
| **Embeddings** | sentence-transformers (local models) |
| **Vector store** | Qdrant (`qdrant-client`, `langchain-qdrant`) |
| **Orchestration** | LangChain & LangChain Community |
| **Text splitting** | LangChain text splitters |
| **Environment** | python-dotenv |
| **Notebook** | Jupyter, ipywidgets |

---

## 📁 Project Structure

```
customer_support/
├── .env                          # Your API keys (create from .env.example; do not commit)
├── .env.example                  # Template for required environment variables
├── .gitignore
├── README.md                     # This file
├── requirements.txt              # Python dependencies
├── customer_support_rag.ipynb    # Main RAG pipeline: load, embed, index, query
│
├── knowledge-base/               # Source documents for RAG (add or edit .txt here)
│   ├── refund_payment_policy.txt
│   ├── warranty_repair_policy.txt
│   ├── order_shipping_policy.txt
│   └── product_support_info.txt
│
├── config/                       # Configuration and settings
├── data/                         # Optional: persist vector store / Qdrant data here
├── notebooks/                    # Extra or experimental notebooks
└── src/                          # Future: refactored Python modules
```

---

## ✅ Prerequisites

- **Python** 3.10 or newer  
- **Google Gemini API key** — [Get one here](https://aistudio.google.com/apikey) (free tier available)  
- **(Optional)** Hugging Face token — only if you use a gated model for embeddings  

---

## 📥 Installation

### 1. Clone or navigate to the project

```bash
cd c:\Users\dell\Desktop\customer_support
```

### 2. Create a virtual environment (recommended)

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

This installs LangChain, LangChain Google Genai, Qdrant client, sentence-transformers, Jupyter, and python-dotenv. The first run may take a few minutes while sentence-transformers downloads its model.

### 4. Verify

```bash
python -c "import langchain; import qdrant_client; print('OK')"
```

You should see `OK` if the main dependencies are installed correctly.

---

## ⚙️ Configuration

### Environment variables

1. Copy the example env file:

   **Windows:**

   ```powershell
   copy .env.example .env
   ```

   **macOS / Linux:**

   ```bash
   cp .env.example .env
   ```

2. Open `.env` in a text editor and set your keys:

   ```env
   # Required: Google Gemini API key
   GEMINI_API_KEY=your_actual_gemini_api_key_here

   # Optional: only if using a gated Hugging Face model for embeddings
   # HF_TOKEN=your_huggingface_token_here
   ```

3. **Never commit `.env`** — it is listed in `.gitignore` to avoid leaking secrets.

---

## 📚 Knowledge Base

The `knowledge-base/` folder holds the text that the RAG system uses to answer questions. Each file focuses on a specific area:

| File | Contents |
|------|----------|
| **refund_payment_policy.txt** | Refunds, return windows (e.g. 7–10 days), payment methods (cards, UPI, net banking, wallets), duplicate payments, failed orders, and when refunds are rejected. |
| **warranty_repair_policy.txt** | Warranty duration (e.g. 6–12 months), what’s covered, exclusions (drops, water, misuse), how to request repair or replacement, and service center process. |
| **order_shipping_policy.txt** | Placing orders, cancellation window, shipping timelines (e.g. 3–7 business days), tracking, delays, and how to report damaged or missing items. |
| **product_support_info.txt** | Product categories, specs, software updates, device care, troubleshooting, and how to contact support (chat, email, phone). |

All documents are plain `.txt` files. You can edit them or add new files; then re-run the **document loading and indexing** cells in the notebook to update the vector store.

---

## 🚀 Usage

1. **Open the notebook**

   - In VS Code / Cursor: open `customer_support_rag.ipynb`  
   - Or start Jupyter: `jupyter notebook` and open the notebook  

2. **Run the notebook in order**

   - **Setup** — Install packages (if needed), load `.env`, and set `GEMINI_API_KEY` (and `HF_TOKEN` if required).  
   - **Load documents** — Load and split the files from `knowledge-base/`.  
   - **Build index** — Create embeddings and store them in Qdrant.  
   - **Query** — Run the RAG chain: enter a customer question and get an answer.  

3. **Ask questions** in natural language, for example:

   - *“What is your return window?”*  
   - *“I was charged twice for my order. What should I do?”*  
   - *“How do I track my shipment?”*  
   - *“Is water damage covered under warranty?”*  

The model will retrieve the relevant policy text and generate an answer based on it.

---

## 💬 Example Questions

| Topic | Example question |
|-------|------------------|
| Refunds | “How long does a refund take to show in my account?” |
| Payments | “I paid but didn’t get an order confirmation. What happens next?” |
| Shipping | “When will my order be delivered? How do I track it?” |
| Warranty | “My device stopped working within a year. Can I get it repaired?” |
| Support | “How can I contact customer support?” |

You can try these in the notebook to see how the system uses different parts of the knowledge base.

---

## 📝 Updating the Knowledge Base

1. Add or edit `.txt` files in `knowledge-base/`.  
2. Keep one topic per file (or clearly separated sections) for better retrieval.  
3. Re-run the notebook cells that:
   - Load documents from `knowledge-base/`  
   - Split text into chunks  
   - Embed chunks and (re)build the Qdrant index  

After that, new or updated content will be used in answers.

---

## 🔧 Troubleshooting

| Issue | What to try |
|-------|------------------|
| **`GEMINI_API_KEY` not set** | Ensure `.env` exists, contains `GEMINI_API_KEY=...`, and that the notebook runs `load_dotenv()` (and optionally `os.environ["GEMINI_API_KEY"] = ...`) before using the LLM. |
| **Import errors** | Run `pip install -r requirements.txt` again inside the same virtual environment you use for the notebook. |
| **Qdrant / connection errors** | If you use a local Qdrant, ensure it’s running. If the notebook uses an in-memory store, restart the kernel and re-run from the top. |
| **Wrong or generic answers** | Check that the right documents are in `knowledge-base/`, re-run indexing, and try queries that clearly match one of the four policy files. |
| **Slow first run** | sentence-transformers downloads a model on first use; later runs are faster. |

---

## 📄 License

This project is provided as-is for use in your own customer support workflows. Modify and extend it as needed.

---

**Built with** LangChain · Google Gemini · Qdrant · sentence-transformers · Jupyter
