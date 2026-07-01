# Salesforce CRM Q&A Assistant (RAG)

_Part of Thomas Hornacek's AI & Analytics portfolio. Skill definitions are grounded in certificate coursework and worked examples._

**One line:** Built a RAG assistant over Salesforce CRM notes/reports (MarketTrend Solutions) that answers free-form sales questions with grounded, source-traceable responses, then self-evaluates on five quality metrics.

## Objective
Give an internal sales team instant, context-aware, factually grounded answers from CRM records (notes, reports, call summaries) instead of manual navigation and inconsistent recall.

## Data
- CRM documents (PDF/text) loaded from a local folder.

## Approach
- **Ingestion & chunking:** LangChain `PyPDFLoader`/`TextLoader` + `RecursiveCharacterTextSplitter` (overlapping chunks preserving semantic context).
- **Embedding & vector store:** `OpenAIEmbeddings` → Chroma vector store persisted locally (`.persist()`).
- **Query & generation:** top-k semantic retrieval → custom prompt template via LangChain `LLMChain` with `ChatOpenAI`, strictly grounded in retrieved context.
- **LLM-based multi-metric evaluation:** a second `LLMChain` scores responses on Groundedness, Relevance, Faithfulness, Context Precision (and further metrics).

## Results
- A grounded, traceable CRM Q&A assistant with built-in LLM-judged evaluation across the five metrics. `[verify]` specific metric scores depend on the run.

## Business read
CRM knowledge is trapped in unstructured notes; a grounded RAG assistant with traceability turns institutional memory into instant, trustworthy answers, freeing reps to focus on closing rather than searching.

---

## Skills demonstrated (grounded)

- **Retrieval-Augmented Generation (RAG)** — Grounding an LLM's answers in retrieved documents — chunk and embed a corpus into a vector store, retrieve the most relevant chunks for a query, and generate an answer conditioned on them.
- **RAG Evaluation (RAGAS)** — Automated, repeatable evaluation of RAG outputs on metrics like faithfulness/groundedness, answer relevance, and context precision — often via an LLM-as-judge (RAGAS framework).
- **Embeddings & Vector Search** — Representing text (or other data) as dense vectors so semantic similarity becomes geometric proximity; retrieval is nearest-neighbor / cosine similarity over a vector store.

---

## Repository contents
- `notebook/` — the original project notebook and data: `MLS_13_Salesforce_CRM_Q&A_Assistant_Final_Version.ipynb`
- `outputs/` — **add your real run outputs here** (figures, metrics, sample results, exported HTML).

## How to run
1. Open the notebook in Google Colab or Jupyter.
2. Provide required API keys via environment variables / secrets (never hardcode).
3. Run cells top to bottom; save outputs into `outputs/`.

> Note: API keys and any PII have been removed from the source. Replace placeholders before running.
