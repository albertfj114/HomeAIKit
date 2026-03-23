# HomeAI Kit — Setup Guide

Follow these steps to go from zero to a running private AI stack. Total time: ~90 minutes (most of that is waiting for downloads).

## Prerequisites

- A Linux machine (Ubuntu, Debian, Mint, etc.) or Synology NAS
- Docker Engine 24+ and Docker Compose v2
- At least 8 GB RAM and 20 GB free disk space
- Internet connection (for pulling Docker images and AI models)

### Check Docker

```bash
docker --version          # Should be 24.x or higher
docker compose version    # Should be v2.x
```

If Docker isn't installed: https://docs.docker.com/engine/install/

## Step 1: Configure (2 minutes)

```bash
cd homeai-kit
cp .env.example .env
```

Edit `.env` and change **at minimum**:

- `POSTGRES_PASSWORD` — use a strong, unique password
- `CHROMA_SERVER_AUTHN_CREDENTIALS` — use a random string for vector DB auth

Optional: adjust ports if you have conflicts (see `.env` comments).

## Step 2: Start the Stack (5-10 minutes)

```bash
docker compose up -d
```

Docker will pull all images on first run. This takes 5-15 minutes depending on your internet speed. Open WebUI (~4 GB) is the largest image.

> **First-run note:** Open WebUI takes 15-20 minutes on first startup to run database migrations and download embedding models. This is a one-time cost — subsequent starts take ~30 seconds. Don't worry if it shows "unhealthy" initially.

Check that everything started:

```bash
docker compose ps
```

You should see 6 containers with status `Up` or `Up (healthy)`:
- `homeai-ollama`
- `homeai-open-webui`
- `homeai-chromadb`
- `homeai-searxng`
- `homeai-n8n`
- `homeai-postgres`

### Troubleshooting: Container not starting?

```bash
docker compose logs <service-name>    # e.g., docker compose logs n8n
```

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues.

## Step 3: Pull an AI Model (10-40 minutes)

Ollama starts empty — you need to download a model.

```bash
# Recommended starter model (2 GB download):
./scripts/pull-models.sh llama3.2:3b

# Or pull directly:
docker exec homeai-ollama ollama pull llama3.2:3b
```

**This is the longest step.** Download times:
- 3B model (~2 GB): 10-20 minutes on typical broadband
- 7B model (~4-5 GB): 20-40 minutes
- 13B model (~8 GB): 30-60 minutes

Verify the model is installed:

```bash
docker exec homeai-ollama ollama list
```

## Step 4: Set Up Open WebUI (2 minutes)

1. Open http://localhost:3000 in your browser
2. Click "Sign Up" to create your admin account
3. Select your model from the dropdown (e.g., `llama3.2:3b`)
4. Start chatting!

> **Note:** If no models appear in the dropdown, the model pull from Step 3 is still in progress. Wait for it to complete.

## Step 5: Set Up n8n (2 minutes)

1. Open http://localhost:5678
2. Create your owner account (email + password)
3. You're in! Import workflows from the `workflows/` folder.

See [WORKFLOWS.md](WORKFLOWS.md) for how to import and use the included workflow templates.

## Step 6: Verify All Services (5 minutes)

Quick health check for every service:

```bash
# Ollama
curl http://localhost:11434/api/tags

# Open WebUI
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000
# Should return: 200

# ChromaDB
curl http://localhost:8000/api/v2/heartbeat
# Should return: {"nanosecond heartbeat": ...}

# SearXNG
curl http://localhost:8080/healthz
# Should return: OK

# n8n
curl -s -o /dev/null -w "%{http_code}" http://localhost:5678
# Should return: 200

# PostgreSQL
docker exec homeai-postgres pg_isready
# Should return: accepting connections
```

## Optional: Enable Extras

To add LibreTranslate, Redis, and ChromaDB Admin:

```bash
docker compose --profile extras up -d
```

LibreTranslate will download language models on first start (2-5 minutes for 4 languages).

## Done!

Your private AI stack is running. Here's what you have:

| Service | URL |
|---------|-----|
| Open WebUI (Chat) | http://localhost:3000 |
| n8n (Workflows) | http://localhost:5678 |
| SearXNG (Search) | http://localhost:8080 |
| ChromaDB API | http://localhost:8000 (localhost only) |
| Ollama API | http://localhost:11434 |

### Next Steps

- Import the workflow templates — see [WORKFLOWS.md](WORKFLOWS.md)
- Add more models: `docker exec homeai-ollama ollama pull mistral:7b`
- Check hardware recommendations — see [HARDWARE.md](HARDWARE.md)

### Managing the Stack

```bash
docker compose down          # Stop everything (data preserved)
docker compose up -d         # Start everything back up
docker compose logs -f       # Watch all logs
docker compose logs -f n8n   # Watch specific service logs
```
