# Semantic Search

A toy semantic search engine that demonstrates text embeddings and cosine similarity. Store 20 documents, enter a query, and get back the 5 most semantically relevant results — ranked by meaning, not keyword overlap.

**What this demonstrates:**
- Generating sentence embeddings with `sentence-transformers`
- Cosine similarity from first principles (numpy)
- Swapping in FAISS as a vector index

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

Then type any query and press Enter. Type `quit` to exit.
