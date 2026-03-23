# HomeAI Kit — Workflow Templates

5 pre-built n8n workflows that demonstrate real use cases for your private AI stack.

## How to Import a Workflow

1. Open n8n at http://localhost:5678
2. Click **Workflows** → **Add Workflow** (or the `+` button)
3. Click the **⋯** menu (top-right) → **Import from File**
4. Select the JSON file from the `workflows/` folder
5. Click **Save**, then **Activate** (toggle in the top-right)

## Workflow 1: RAG Chat with Documents

**File:** `workflows/rag-chat-with-docs.json`

Upload a document, then ask questions about it. The workflow chunks the text, embeds it into ChromaDB, then uses those embeddings as context for Ollama to generate an answer.

### How it works

1. You POST a document with a question
2. n8n chunks the text into ~500 character pieces
3. Each chunk is embedded via Ollama (nomic-embed-text)
4. Embeddings are stored in ChromaDB
5. Your question is embedded and used to find relevant chunks
6. Relevant chunks + your question are sent to Ollama for a final answer

### Usage

```bash
# First, pull the embedding model:
docker exec homeai-ollama ollama pull nomic-embed-text

# Ingest a document:
curl -X POST http://localhost:5678/webhook/rag-ingest \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Your document text here...",
    "collection": "my-docs",
    "source": "readme.txt"
  }'

# Ask a question:
curl -X POST http://localhost:5678/webhook/rag-query \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is this document about?",
    "collection": "my-docs"
  }'
```

### Required services
- Ollama (with `nomic-embed-text` and a chat model)
- ChromaDB
- n8n

---

## Workflow 2: Private Web Search

**File:** `workflows/private-web-search.json`

Search the web privately via SearXNG, then get an AI-generated summary of the results.

### How it works

1. You POST a search query
2. n8n queries SearXNG's JSON API
3. Top 5 results are extracted (title, URL, snippet)
4. Results are sent to Ollama with a summarization prompt
5. You get back a concise summary with source links

### Usage

```bash
curl -X POST http://localhost:5678/webhook/search \
  -H "Content-Type: application/json" \
  -d '{"query": "best practices for docker security 2024"}'
```

### Required services
- SearXNG
- Ollama
- n8n

---

## Workflow 3: Translation Pipeline

**File:** `workflows/translation-pipeline.json`

Translate text between languages using LibreTranslate.

### How it works

1. You POST text with a target language
2. n8n calls LibreTranslate's API
3. Translated text is returned

### Usage

```bash
curl -X POST http://localhost:5678/webhook/translate \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello, how are you?",
    "source": "en",
    "target": "es"
  }'
```

### Required services
- LibreTranslate (requires extras profile: `docker compose --profile extras up -d`)
- n8n

---

## Workflow 4: Knowledge Base Ingest

**File:** `workflows/knowledge-base-ingest.json`

Send documents to be automatically chunked, embedded, and stored in ChromaDB for later querying.

### How it works

1. You POST a document (text content + metadata)
2. n8n chunks the text into overlapping pieces
3. Each chunk is embedded via Ollama
4. Embeddings are stored in ChromaDB with metadata

### Usage

```bash
# Pull the embedding model first:
docker exec homeai-ollama ollama pull nomic-embed-text

# Ingest a document:
curl -X POST http://localhost:5678/webhook/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "text": "The full text of your document...",
    "collection": "knowledge-base",
    "metadata": {
      "source": "meeting-notes-2024-03.txt",
      "author": "team",
      "date": "2024-03-15"
    }
  }'
```

### Required services
- Ollama (with `nomic-embed-text`)
- ChromaDB
- n8n

---

## Workflow 5: Web Scrape & Summarize

**File:** `workflows/web-scrape-summarize.json`

Give it a URL, get back an AI-generated summary of the page content.

### How it works

1. You POST a URL
2. n8n fetches the page content
3. HTML is stripped, text is extracted
4. Text is sent to Ollama for summarization
5. Summary is returned

### Usage

```bash
curl -X POST http://localhost:5678/webhook/summarize \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/article"}'
```

### Required services
- Ollama
- n8n

---

## Notes

- All workflows use **webhook triggers** — they respond to HTTP POST requests
- Webhook URLs follow the pattern: `http://localhost:5678/webhook/<path>`
- Workflows must be **activated** in n8n to respond to webhooks
- The RAG workflows require the `nomic-embed-text` embedding model in addition to your chat model
- ChromaDB collections are created automatically on first use
