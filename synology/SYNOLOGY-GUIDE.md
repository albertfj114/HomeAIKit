# HomeAI Kit — Synology NAS Setup Guide

This guide covers running HomeAI Kit on Synology NAS devices running DSM 7.x.

## Prerequisites

- Synology NAS with DSM 7.2 or later
- Docker installed via Package Center (Container Manager)
- SSH access enabled (Control Panel → Terminal & SNMP → Enable SSH)
- At least 8 GB RAM (16 GB+ recommended for 7B models)

## Quick Start

### 1. Enable SSH and Connect

```bash
ssh your-username@your-nas-ip
```

### 2. Upload the Kit

Copy the HomeAI Kit folder to your NAS:

```bash
# From your local machine:
scp -r homeai-kit/ your-username@your-nas-ip:/volume1/docker/homeai-kit/
```

### 3. Apply the Synology Override

```bash
cd /volume1/docker/homeai-kit
cp synology/docker-compose.override.yml .
```

### 4. Create Data Directories

```bash
sudo mkdir -p /volume1/docker/homeai/{ollama,open-webui,chromadb,postgres,n8n,libretranslate,redis}
sudo chown -R 1026:100 /volume1/docker/homeai/
```

> **Note:** `1026` is the default UID for the first admin user on Synology. Check yours with `id -u`.

### 5. Configure Environment

```bash
cp .env.example .env
nano .env  # or use vi
```

Change at minimum:
- `POSTGRES_PASSWORD` — set a strong password
- `CHROMA_SERVER_AUTHN_CREDENTIALS` — set a random token

### 6. Start the Stack

On Synology, Docker may not be in your PATH:

```bash
/usr/local/bin/docker compose up -d
```

### 7. Pull a Model

```bash
/usr/local/bin/docker exec homeai-ollama ollama pull llama3.2:3b
```

This will take 10-40 minutes depending on your internet speed.

### 8. Access Services

Open in your browser (replace `your-nas-ip`):

| Service | URL |
|---------|-----|
| Open WebUI | `http://your-nas-ip:3000` |
| n8n | `http://your-nas-ip:5678` |
| SearXNG | `http://your-nas-ip:8080` |

## Synology-Specific Notes

### Docker Path

Synology's Docker binary is at `/usr/local/bin/docker`, not in the default PATH. Either:
- Use the full path: `/usr/local/bin/docker compose ...`
- Or add to PATH: `export PATH=/usr/local/bin:$PATH`

### Permissions

The override file sets n8n to run as user `1026:100` (default Synology admin). If your UID differs, update the `user:` field in `docker-compose.override.yml`:

```bash
# Check your UID
id -u
# Then update the override:
nano docker-compose.override.yml
```

### Memory Considerations

| NAS Model | RAM | Recommendation |
|-----------|-----|----------------|
| DS220+ / DS720+ | 2-18 GB | Use 3B models only. Skip LibreTranslate if < 8 GB. |
| DS923+ | 4-32 GB | Full core stack. 7B models work at 16 GB+. |
| DS1621+ / DS1821+ | 4-32 GB | Full stack comfortable. 13B models at 32 GB. |

### Using Container Manager UI

If you prefer the DSM GUI over SSH:

1. Open **Container Manager** from DSM
2. Go to **Project** → **Create**
3. Set project name: `homeai-kit`
4. Set path: `/volume1/docker/homeai-kit`
5. It will auto-detect `docker-compose.yml` and `docker-compose.override.yml`
6. Click **Build** then **Start**

> **Limitation:** Container Manager may not support the `--profile` flag. To start extras, edit the override file and remove the `profiles:` section from the services you want.

## Troubleshooting

### "Permission denied" on volumes

```bash
sudo chown -R 1026:100 /volume1/docker/homeai/
```

### Ollama is very slow

The J4125 CPU (DS720+) is not fast for LLM inference. Expect:
- 3B models: ~2-5 tokens/second (usable for short queries)
- 7B models: ~0.5-1 token/second (very slow, not recommended)

### Container Manager doesn't show all services

Extras-profile services won't appear unless you remove the `profiles:` lines from the compose files.

### Port conflicts with other containers

If you already run services on these ports, change them in `.env`:
```bash
WEBUI_PORT=3001       # instead of 3000
N8N_PORT=5679         # instead of 5678
SEARXNG_PORT=8081     # instead of 8080
```
