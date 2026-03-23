# HomeAI Kit — Design Spec

**Date:** 2026-03-22
**Product:** Self-hosted private AI stack, packaged as a Gumroad digital download ($29)
**Target audience:** Home lab enthusiasts (any Linux box) + Synology NAS owners

---

## Problem

Running a private AI stack at home requires assembling 6+ services from separate tutorials, debugging networking issues, and wiring them together. This takes 20-40 hours for most people. No one sells a validated, pre-configured bundle.

## Solution

A single `.zip` containing a tested `docker-compose.yml` that brings up a complete private AI stack in one command, plus modular stacks for users who want individual pieces. Includes 5 pre-built n8n workflow templates that demonstrate real use cases.

---

## Product Structure

```
homeai-kit/
├── docker-compose.yml              # Full stack — one command, everything
├── .env.example                    # All variables documented with defaults
│
├── stacks/                         # Modular — pick what you need
│   ├── llm/docker-compose.yml      # Ollama + Open WebUI
│   ├── rag/docker-compose.yml      # ChromaDB + ChromaDB Admin
│   ├── search/docker-compose.yml   # SearXNG
│   ├── automation/docker-compose.yml # n8n + PostgreSQL
│   └── extras/docker-compose.yml   # LibreTranslate, Redis (optional)
│
├── config/
│   ├── searxng/settings.yml        # Pre-tuned SearXNG config
│   └── searxng/limiter.toml        # Rate limiting disabled (private use)
│
├── workflows/                      # n8n workflow JSON exports
│   ├── rag-chat-with-docs.json     # Upload PDF → chunk → embed → chat
│   ├── private-web-search.json     # Query → SearXNG → Ollama summary
│   ├── translation-pipeline.json   # Text in → LibreTranslate → text out
│   ├── knowledge-base-ingest.json  # Watch folder → auto-embed to ChromaDB
│   └── web-scrape-summarize.json   # URL → scrape → Ollama summarize
│
├── scripts/
│   └── pull-models.sh              # Helper to pull default Ollama model with progress
│
├── synology/
│   ├── docker-compose.override.yml # DSM volume path overrides
│   └── SYNOLOGY-GUIDE.md           # DSM-specific setup (Container Manager, permissions)
│
├── docs/
│   ├── SETUP.md                    # 90-minute zero-to-running checklist
│   ├── HARDWARE.md                 # What runs on what (RAM/CPU requirements)
│   ├── WORKFLOWS.md                # How to import & use each workflow
│   └── TROUBLESHOOTING.md          # Common issues & fixes
│
├── LICENSES.md                     # All service licenses listed
└── README.md                       # Product overview, quick start
```

---

## Service Architecture

### Full Stack (docker-compose.yml)

All services share a single Docker network (`homeai-net`). Modular stacks join the same external network by name, so services can communicate regardless of how they were started.

**Core services (always started):**

| Service | Image | Host Port → Container | Purpose |
|---------|-------|----------------------|---------|
| Ollama | `ollama/ollama:latest` | 11434→11434 | Local LLM inference |
| Open WebUI | `ghcr.io/open-webui/open-webui:main` | 3000→8080 | Chat interface for Ollama |
| ChromaDB | `chromadb/chroma:latest` | 127.0.0.1:8000→8000 | Vector database for RAG (localhost-only) |
| SearXNG | `searxng/searxng:latest` | 8080→8080 | Private meta-search engine |
| n8n | `n8nio/n8n:latest` | 5678→5678 | Workflow automation |
| PostgreSQL | `postgres:16-alpine` | 5432→5432 | n8n backend database |

**Optional services (--profile extras):**

| Service | Image | Host Port → Container | Purpose |
|---------|-------|----------------------|---------|
| LibreTranslate | `libretranslate/libretranslate:latest` | 5000→5000 | ML translation API |
| Redis | `redis:7-alpine` | 6379→6379 | Caching layer |
| ChromaDB Admin | `ghcr.io/flanker/chromadb-admin:latest` | 3002→3000 | Vector DB management UI |

### Service Dependencies

```
Open WebUI → Ollama (OLLAMA_BASE_URL)
n8n → PostgreSQL (DB backend)
n8n → Ollama (via workflow HTTP requests)
n8n → ChromaDB (via workflow HTTP requests)
n8n → SearXNG (via workflow HTTP requests)
```

### Docker Compose Profiles

- Default: `docker compose up -d` starts all core services
- Extras: `docker compose --profile extras up -d` adds LibreTranslate, Redis, ChromaDB Admin

### Data Persistence

All data stored in named Docker volumes:

| Volume | Service | Contains |
|--------|---------|----------|
| `ollama_data` | Ollama | Downloaded models |
| `openwebui_data` | Open WebUI | Chat history, settings |
| `chromadb_data` | ChromaDB | Vector embeddings |
| `searxng_data` | SearXNG | Runtime state |
| `n8n_data` | n8n | Workflows, credentials |
| `postgres_data` | PostgreSQL | n8n database |

---

## Modular Stacks (stacks/)

Each stack is a self-contained docker-compose that joins the same external network (`homeai-net`) used by the full stack, allowing services from different stacks to communicate.

**Setup:** `docker network create homeai-net` (once, before starting any stack)

### stacks/llm/
- Ollama + Open WebUI
- Open WebUI configured to connect to Ollama on shared network
- Standalone use case: just want a local ChatGPT alternative

### stacks/rag/
- ChromaDB + ChromaDB Admin
- Exposes vector DB on shared network
- Standalone use case: vector storage for any app

### stacks/search/
- SearXNG with pre-tuned settings
- Standalone use case: private search engine

### stacks/automation/
- n8n + PostgreSQL
- Standalone use case: workflow automation without the AI stack

### stacks/extras/
- LibreTranslate + Redis
- Both optional, both on shared network

---

## Synology Variant

A `docker-compose.override.yml` that remaps bind-mount paths to DSM conventions:

- Linux default: `./data/<service>/`
- Synology override: `/volume1/docker/homeai/<service>/`

Also addresses:
- DSM Container Manager import instructions
- Permission fixes (PUID/PGID)
- Memory limits for constrained NAS hardware
- Which services to skip on low-RAM NAS (< 8 GB)

---

## n8n Workflow Templates (5 total)

### 1. RAG Chat with Documents
- **Trigger:** Webhook (HTTP POST with PDF/text)
- **Flow:** Extract text → chunk (500 char, 50 overlap) → embed via Ollama → store in ChromaDB → query with user question → Ollama generates answer with context
- **Services:** n8n, Ollama, ChromaDB

### 2. Private Web Search
- **Trigger:** Webhook (HTTP POST with query)
- **Flow:** Query SearXNG → collect top 5 results → Ollama summarizes findings → return structured response
- **Services:** n8n, SearXNG, Ollama

### 3. Translation Pipeline
- **Trigger:** Webhook (HTTP POST with text + target language)
- **Flow:** Detect source language → LibreTranslate API → return translation
- **Services:** n8n, LibreTranslate

### 4. Knowledge Base Ingest
- **Trigger:** Webhook (HTTP POST with file upload) — not a file watcher, since inotify events do not reliably propagate into Docker containers via volume mounts
- **Flow:** Receive file → extract text → chunk → embed via Ollama → store in ChromaDB with metadata
- **Services:** n8n, Ollama, ChromaDB

### 5. Web Scrape & Summarize
- **Trigger:** Webhook (HTTP POST with URL)
- **Flow:** Fetch page → extract text → Ollama summarize → optionally embed in ChromaDB → return summary
- **Services:** n8n, Ollama, ChromaDB (optional)

---

## Environment Configuration (.env.example)

```env
# === Ollama ===
# No auto-pull env var exists. Models are pulled manually after startup:
#   docker exec ollama ollama pull llama3.2:3b
# See SETUP.md for the full model pull step.

# === Open WebUI ===
WEBUI_PORT=3000               # Host port (container listens on 8080 internally)

# === PostgreSQL (n8n backend) ===
POSTGRES_USER=homeai
POSTGRES_PASSWORD=changeme-generate-a-real-password
POSTGRES_DB=n8n

# === n8n ===
N8N_PORT=5678
# n8n uses interactive owner signup on first visit (no env-var auth).
# Visit http://localhost:5678 after startup to create your admin account.

# === ChromaDB ===
CHROMA_PORT=8000
# ChromaDB token auth (recommended — prevents LAN access to your embeddings)
CHROMA_SERVER_AUTHN_CREDENTIALS=changeme-generate-a-token
CHROMA_SERVER_AUTHN_PROVIDER=chromadb.auth.token_authn.TokenAuthenticationServerProvider

# === SearXNG ===
SEARXNG_PORT=8080

# === Optional: LibreTranslate ===
LIBRETRANSLATE_PORT=5000
LT_LOAD_ONLY=en,es,fr,de,it,pt   # Limit languages to avoid downloading all 30+ packs

# === Optional: Redis ===
REDIS_PORT=6379
```

---

## Hardware Requirements

| Setup | RAM | CPU | Storage | What runs well |
|-------|-----|-----|---------|----------------|
| Minimum | 8 GB | 4 cores | 20 GB | Ollama (3B model) + Open WebUI + SearXNG |
| Recommended | 16 GB | 4+ cores | 50 GB | Full core stack with 7B models |
| Full | 32 GB+ | 8+ cores | 100 GB+ | Everything + larger models (13B+) |

**Synology-specific:**
- DS720+ (J4125, 2-18 GB): Can run everything except large Ollama models. Use 3B models.
- DS923+ (Ryzen R1600, 4-32 GB): Full stack comfortable with 7B models.
- DS1621+ and above: Full stack with 13B+ models.

---

## Deliverable

A `.zip` file sold on Gumroad for $29 containing the entire folder structure above. Buyer downloads, unzips, copies `.env.example` to `.env`, edits passwords, runs `docker compose up -d`.

## Distribution & Marketing

### Step 0: Validation Post (Before Gumroad — Do This First)

Post on r/selfhosted and r/synology to validate demand before spending time on Gumroad listing:

**Subreddits:** r/selfhosted (550K+), r/synology (100K+), r/ollama, r/homelab
**Timing:** Post on a Tuesday or Wednesday morning (peak engagement)

**Title:** `I built a single docker-compose that brings up a complete private AI stack — Ollama + Open WebUI + ChromaDB + n8n + SearXNG`

**Body:**
```
I've been running a self-hosted AI stack on my home server for the past 6 months and got tired
of piecing together configs from 10 different tutorials every time I wanted to set it up on a
new machine.

So I built a single docker-compose.yml that brings up the whole thing with one command:

- **Ollama** — local LLM inference (run llama3, mistral, etc. privately)
- **Open WebUI** — ChatGPT-like interface for your local models
- **ChromaDB** — vector database for RAG (chat with your own documents)
- **n8n** — workflow automation connecting all the pieces
- **SearXNG** — private meta-search engine

Everything is pre-configured to talk to each other. Services are on a shared Docker network,
health checks are set up, and data persists across restarts.

I also built 5 n8n workflow templates that actually use the stack:
1. **RAG Chat** — upload a PDF, it chunks/embeds it, then you can ask questions about it
2. **Private Web Search** — searches via SearXNG, then Ollama summarizes the results
3. **Knowledge Base Ingest** — send documents via webhook, auto-embeds into ChromaDB
4. **Web Scrape & Summarize** — give it a URL, get an AI summary back
5. **Translation Pipeline** — text in, translated text out (via LibreTranslate, optional)

Hardware: runs fine on anything with 8GB+ RAM and 4 cores. I run it on an old MacBook
running Linux and a Synology DS720+.

Thinking about packaging this up as a proper kit with docs, troubleshooting guide,
hardware compatibility matrix, and a Synology-specific variant.

Would anyone find this useful? DM me if you want to try the docker-compose.

**Edit:** If there's enough interest I'll put together a polished version with setup docs
and the workflow templates included.
```

**Decision criteria:**
- < 10 DMs: Market doesn't care. Pivot or reframe.
- 10-20 DMs: Moderate interest. Ship at $29, iterate based on feedback.
- 20-50 DMs: Strong signal. Ship at $29, start Gumroad immediately.
- 50+ DMs: Exceptional. Consider $39-49 pricing.

**What to send DMs:** A free preview — the docker-compose.yml only (no workflows, no docs). This validates the core product and creates a natural upsell to the full kit.

### Step 1: Gumroad Listing

After validation, create the Gumroad product page:
- Product page with screenshots of Open WebUI, n8n workflows, service dashboard
- Cover image showing the stack diagram
- Description emphasizing "one command, 90 minutes to running"

### Step 2: Growth Path

Kit → YouTube content ("Private AI on a $400 NAS") → Skool community ($20/mo) → sponsorships (Tailscale, UGREEN, Hetzner all pay homelab creators)

## Revenue Projection

| Sales/Month | Revenue |
|-------------|---------|
| 20 | $580 |
| 50 | $1,450 |
| 100 | $2,900 |
| 200 | $5,800 |

---

## Testing Strategy

### Test Environment: MacBook Linux Mint (192.168.0.15)

Before shipping, the full stack and modular stacks must be validated on the MacBook Linux Mint server:

- **IP:** 192.168.0.15
- **CPU:** Intel i7-4558U (2 cores / 4 threads)
- **RAM:** 16 GB
- **Storage:** 456 GB SSD (~377 GB free)
- **OS:** Linux Mint (headless)
- **Docker:** Installed, running, at `/opt/docker/`

**Pre-test cleanup:** Stop existing services (Ollama, ChromaDB, LibreTranslate, SearXNG, scraper-control) that would conflict on the same ports. The kit should start cleanly on a machine with Docker but no conflicting services.

### Test Plan

**Phase 1 — Full Stack Cold Start**
1. SSH into Linux Mint, create test directory: `/opt/docker/homeai-kit-test/`
2. Copy kit files to test directory
3. Copy `.env.example` to `.env`, set real passwords
4. Run `docker compose up -d`
5. Verify all core services are healthy: `docker compose ps`
6. Verify each service responds:
   - Ollama: `curl http://localhost:11434/api/tags`
   - Open WebUI: `curl -s -o /dev/null -w "%{http_code}" http://localhost:3000`
   - ChromaDB: `curl http://localhost:8000/api/v2/heartbeat`
   - SearXNG: `curl http://localhost:8080/healthz`
   - n8n: `curl -s -o /dev/null -w "%{http_code}" http://localhost:5678`
   - PostgreSQL: `docker exec homeai-postgres pg_isready`
7. Run `scripts/pull-models.sh` — verify model downloads successfully
8. Open WebUI: confirm model appears in model list after pull
9. Test extras profile: `docker compose --profile extras up -d`
10. Verify LibreTranslate, Redis, ChromaDB Admin respond

**Phase 2 — Modular Stacks**
1. `docker compose down` (stop full stack)
2. `docker network create homeai-net`
3. Start stacks individually: llm → rag → search → automation
4. Verify cross-stack communication (e.g., n8n can reach Ollama via `http://ollama:11434`)

**Phase 3 — Workflow Validation**
1. Import each n8n workflow JSON via the n8n UI
2. Test RAG Chat: POST a text document, ask a question, verify answer references the document
3. Test Private Web Search: POST a query, verify summarized results
4. Test Knowledge Base Ingest: POST a file, verify embedding appears in ChromaDB
5. Test Web Scrape & Summarize: POST a URL, verify summary returned
6. Test Translation Pipeline (extras profile): POST text, verify translation

**Phase 4 — Synology Variant (on DS720+)**
1. Copy kit to Synology: `/volume1/docker/homeai-kit-test/`
2. Apply override: `cp synology/docker-compose.override.yml .`
3. Run `/usr/local/bin/docker compose up -d`
4. Repeat Phase 1 health checks
5. Note: Ollama on J4125 will be slow — verify it works, document expected performance

### Pass Criteria

- All core services start and respond within 2 minutes (excluding model pull)
- All 5 workflow templates import without errors
- At least 3/5 workflows execute successfully end-to-end
- Synology variant starts without path/permission errors
- `docker compose down && docker compose up -d` brings everything back cleanly

---

## Ollama Model Initialization

Ollama does not support auto-pulling models via environment variable. The setup guide must include an explicit post-startup step:

1. Wait for `ollama` container to be healthy
2. Run: `docker exec ollama ollama pull llama3.2:3b` (or user's chosen model)
3. Wait for download to complete (~2 GB for 3B, ~5 GB for 7B — 10-40 min on typical home connections)
4. Verify: `docker exec ollama ollama list`

Open WebUI will show "no models available" until this completes. SETUP.md must warn about this clearly.

**Optional enhancement:** Include a `scripts/pull-models.sh` helper that pulls a default model and shows progress.

---

## Licensing

All services are open source but with varying licenses:

| Service | License | Implication for $29 product |
|---------|---------|----------------------------|
| Ollama | MIT | No restrictions |
| Open WebUI | MIT | No restrictions |
| ChromaDB | Apache 2.0 | No restrictions |
| SearXNG | AGPL-3.0 | Fine — we don't modify or distribute the source |
| PostgreSQL | PostgreSQL License | No restrictions |
| n8n | Sustainable Use License | Grey area — we sell config files referencing n8n, not n8n itself |
| LibreTranslate | AGPL-3.0 | Fine — same as SearXNG |
| Redis | Redis Source Available License (RSAL) | Fine for self-hosted use |

**Key note:** The product ships Docker Compose configuration files and n8n workflow JSON exports. It does not bundle, redistribute, or modify any of these services. The buyer pulls official images from Docker Hub. A `LICENSES.md` file in the kit will list all service licenses for transparency.

**Recommended:** Verify n8n's Sustainable Use License permits referencing n8n in a paid configuration product before launch.

---

## Out of Scope (V1)

- No custom application code (just Docker configs + n8n workflows)
- No web UI/dashboard for the kit itself
- No auto-update mechanism
- No Kubernetes/Swarm support
- No GPU passthrough config (Ollama handles CPU-only gracefully)
