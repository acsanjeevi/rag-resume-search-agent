# RAG-Based Intelligent Search Agent

> **An enterprise-grade Retrieval-Augmented Generation (RAG) search platform** built with MongoDB Atlas Vector Search, Mistral AI embeddings, Groq AI reranking, and a React Material UI frontend.

---

## Overview

This project is a full-stack AI agent that enables **intelligent semantic search** over structured documents (test cases, user stories, resumes) using multiple search strategies — from simple keyword matching to advanced vector similarity, hybrid fusion, and LLM-powered reranking.

It was built to demonstrate real-world RAG pipeline engineering including data ingestion, embedding generation, multi-strategy retrieval, and an interactive UI — all wired together end-to-end.

---

## Live Architecture

```
Excel / JSON Data
      │
      ▼
 Data Conversion  ──►  Mistral AI Embeddings  ──►  MongoDB Atlas
  (ConvertToJson)          (batch generation)        (Vector + BM25)
                                                           │
                                    ┌──────────────────────┘
                                    ▼
                         Query Preprocessing
                    (normalization, synonyms, abbreviations)
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              Vector Search    BM25 Search    Hybrid Search
                    │               │               │
                    └───────────────┴───────────────┘
                                    │
                                    ▼
                          Groq AI Reranking
                       (LLM-powered relevance scoring)
                                    │
                                    ▼
                       Summarization & Deduplication
                                    │
                                    ▼
                         React UI (Material Design)
```

---

## Key Features

| Feature | Description |
|---|---|
| **Vector Search** | Semantic similarity search using Mistral AI embeddings stored in MongoDB Atlas |
| **BM25 Full-Text Search** | Keyword-based relevance ranking via MongoDB Atlas Search |
| **Hybrid Search** | Configurable blend of BM25 + vector scores using Reciprocal Rank Fusion (RRF) |
| **LLM Reranking** | Groq AI (GPT-class model) reranks top results for precise relevance |
| **Query Preprocessing** | NLP pipeline: normalization, synonym expansion, abbreviation mapping |
| **Summarization & Dedup** | Groq AI-powered result summarization and duplicate removal |
| **Prompt Schema Manager** | Configurable schema management for prompt engineering |
| **Batch Embedding Pipeline** | Efficient bulk embedding generation with concurrency control |
| **Job Tracking** | Async job tracking for long-running embedding operations |
| **Dark / Light Theme** | Enterprise Material UI with full theme toggle |
| **Metadata Filtering** | Dynamic filters by module, priority, risk, automation type |

---

## Tech Stack

**Backend**
- Node.js + Express
- MongoDB Atlas (Vector Search + BM25 / Atlas Search)
- Mistral AI (`mistral-embed`) — embedding generation
- Groq AI (`openai/gpt-oss-120b`) — reranking & summarization
- Multer — file uploads
- dotenv, cors, axios

**Frontend**
- React 18
- Material UI v5 (MUI)
- MUI DataGrid
- notistack (toast notifications)
- Axios

**AI / ML**
- Retrieval-Augmented Generation (RAG) pipeline
- Dense vector embeddings (1024-dim)
- BM25 sparse retrieval
- Reciprocal Rank Fusion (hybrid scoring)
- LLM-based cross-encoder reranking

---

## Project Structure

```
rag-resume-search-agent/
├── server/
│   └── index.js              # Express API server + all route handlers
├── client/
│   └── src/
│       ├── App.js             # Main app with sidebar navigation
│       └── components/
│           ├── data/
│           │   ├── ConvertToJson.js     # Upload & convert Excel/JSON
│           │   └── EmbeddingsStore.js   # Generate & store embeddings
│           ├── search/
│           │   ├── QuerySearch.js       # Vector similarity search
│           │   ├── BM25Search.js        # Full-text BM25 search
│           │   ├── HybridSearch.js      # Hybrid RRF search
│           │   └── RerankingSearch.js   # LLM reranking
│           └── processing/
│               ├── QueryPreprocessing.js   # NLP query processing
│               ├── SummarizationDedup.js   # AI summarization
│               └── PromptSchemaManager.js  # Prompt schema config
├── src/
│   ├── scripts/
│   │   ├── embeddings/        # Batch embedding scripts
│   │   ├── search/            # Standalone search scripts
│   │   ├── query-preprocessing/  # NLP pipeline modules
│   │   └── utilities/         # Mistral + Groq client wrappers
│   ├── config/
│   │   ├── testcases-vector-index.json    # Atlas vector index config
│   │   ├── testcases-bm25-index.json      # Atlas BM25 index config
│   │   ├── user-stories-vector-index.json
│   │   └── user-stories-bm25-index.json
│   └── data/                  # Converted JSON data files
├── releases/
│   └── 1.21.2/stories/        # Sample user stories
├── .env.example               # Environment variable template
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB Atlas account with a cluster
- Mistral AI API key — [console.mistral.ai](https://console.mistral.ai/)
- Groq AI API key — [console.groq.com](https://console.groq.com/)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/acsanjeevi/rag-resume-search-agent.git
cd rag-resume-search-agent

# 2. Install all dependencies (root + client)
npm install

# 3. Configure environment variables
cp .env.example .env
# Edit .env and fill in your MongoDB URI, Mistral key, and Groq key

# 4. Start the development server (API + React UI together)
npm run dev
```

The app opens at **http://localhost:3000** (React) and the API runs at **http://localhost:3001**.

---

## MongoDB Atlas Setup

### Step 1 — Create Collections
Create two collections in your MongoDB Atlas cluster:
- `test_cases`
- `user_stories`

### Step 2 — Create Vector Search Index
Use the index definitions in `src/config/testcases-vector-index.json` and `src/config/user-stories-vector-index.json` to create **Atlas Vector Search** indexes.

### Step 3 — Create BM25 / Atlas Search Index
Use `src/config/testcases-bm25-index.json` and `src/config/user-stories-bm25-index.json` to create **Atlas Search (BM25)** indexes.

### Step 4 — Load Data & Generate Embeddings
1. Go to the **Data** tab in the UI
2. Upload an Excel or JSON file using **Convert to JSON**
3. Click **Store Embeddings** to generate Mistral embeddings and push to MongoDB

---

## Search Modes Explained

### Vector Search
Converts your query to a 1024-dim embedding using Mistral AI, then uses MongoDB Atlas `$vectorSearch` to find the most semantically similar documents.

### BM25 Search
Uses MongoDB Atlas Search with BM25 scoring for classic keyword-based full-text retrieval with configurable field weights.

### Hybrid Search
Combines BM25 and vector search scores using **Reciprocal Rank Fusion (RRF)**. You can tune the BM25 vs. vector weight ratio with a live slider.

### Reranking Search
Runs hybrid search, then sends top-N results to **Groq AI** for LLM-based cross-encoder reranking — getting the most precise relevance ordering.

---

## Environment Variables

Copy `.env.example` to `.env` and fill in the values:

```env
MONGODB_URI="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/"
DB_NAME="db_stories_tests"
COLLECTION_NAME="test_cases"
VECTOR_INDEX_NAME="vector_index_test_cases"
BM25_INDEX_NAME="bm25_search"
USER_STORIES_COLLECTION_NAME="user_stories"
USER_STORIES_VECTOR_INDEX_NAME="vector_index_user_story"
MISTRAL_API_KEY="your_mistral_api_key_here"
MISTRAL_EMBEDDING_MODEL="mistral-embed"
GROQ_API_KEY="your_groq_api_key_here"
GROQ_RERANK_MODEL="openai/gpt-oss-120b"
GROQ_SUMMARIZATION_MODEL="openai/gpt-oss-120b"
```

---

## Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start both backend API and React frontend |
| `npm run server` | Start Express API server only |
| `npm run client` | Start React frontend only |
| `npm run build` | Build React frontend for production |

---

## About the Author

**Sanjeevi** — AI/ML Engineer & Full-Stack Developer  
Building intelligent search systems with RAG, vector databases, and LLMs.

- GitHub: [github.com/acsanjeevi](https://github.com/acsanjeevi)

---

## License

MIT
