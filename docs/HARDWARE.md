# HomeAI Kit — Hardware Compatibility

## Minimum Requirements

| Component | Minimum | Recommended | Full |
|-----------|---------|-------------|------|
| **RAM** | 8 GB | 16 GB | 32 GB+ |
| **CPU** | 4 cores | 4+ cores | 8+ cores |
| **Storage** | 20 GB free | 50 GB free | 100 GB+ free |
| **Docker** | 24.x+ | 24.x+ | 24.x+ |

## What Runs at Each Level

### 8 GB RAM (Minimum)
- Ollama with 3B models (llama3.2:3b, phi3:mini)
- Open WebUI
- SearXNG
- n8n + PostgreSQL
- **Skip:** LibreTranslate (too memory-hungry), larger models

### 16 GB RAM (Recommended)
- Everything above, plus:
- 7B models (llama3.1:7b, mistral:7b, gemma2:9b)
- ChromaDB with moderate-sized collections
- LibreTranslate (with 4 languages)
- Redis

### 32 GB+ RAM (Full)
- Everything above, plus:
- 13B models (llama3.1:13b, codellama:13b)
- Large ChromaDB collections (100K+ documents)
- LibreTranslate with all languages
- Multiple models loaded simultaneously

## Ollama Model Sizes

| Model | Parameters | Download | RAM Needed |
|-------|-----------|----------|------------|
| llama3.2:3b | 3B | ~2 GB | ~4 GB |
| phi3:mini | 3.8B | ~2.3 GB | ~4.5 GB |
| mistral:7b | 7B | ~4.1 GB | ~6 GB |
| llama3.1:8b | 8B | ~4.7 GB | ~7 GB |
| gemma2:9b | 9B | ~5.4 GB | ~7.5 GB |
| llama3.1:13b | 13B | ~7.4 GB | ~10 GB |
| codellama:13b | 13B | ~7.4 GB | ~10 GB |

> RAM needed = model size + ~2 GB for the other services.

## Synology NAS Compatibility

| NAS Model | CPU | Max RAM | Recommended Models | Notes |
|-----------|-----|---------|-------------------|-------|
| DS220+ | J4025 (2C) | 6 GB | 3B only | Tight on RAM, slow inference |
| DS720+ | J4125 (4C) | 18 GB | 3B, possibly 7B | Your best bet with RAM upgrade |
| DS920+ | J4125 (4C) | 8 GB | 3B only | Limited by stock RAM |
| DS923+ | R1600 (2C/4T) | 32 GB | 3B, 7B | Good CPU, expandable RAM |
| DS1621+ | V1500B (4C) | 32 GB | 3B, 7B, 13B | Best all-around |
| DS1821+ | V1500B (4C) | 32 GB | 3B, 7B, 13B | Same CPU, 8 bays |

### Synology Performance Expectations

The Celeron J4125 (DS720+/DS920+) runs Ollama but is slow:
- **3B models:** ~2-5 tokens/second (usable for short queries)
- **7B models:** ~0.5-1 token/second (functional but slow)
- **13B models:** Not recommended

The Ryzen R1600 (DS923+) is better:
- **3B models:** ~5-8 tokens/second
- **7B models:** ~2-3 tokens/second

## Other Tested Platforms

| Platform | Notes |
|----------|-------|
| Ubuntu 22.04+ | Primary target, works great |
| Debian 12+ | Works great |
| Linux Mint 21+ | Tested, works great |
| Raspberry Pi 5 (8 GB) | 3B models only, slow but functional |
| macOS (Docker Desktop) | Works, but native Ollama is faster |
| Windows (WSL2) | Works via Docker Desktop + WSL2 |

## Tips for Low-RAM Systems

1. Start with the smallest useful model: `llama3.2:3b`
2. Don't enable the extras profile unless you need it
3. Set memory limits in docker-compose.override.yml:
   ```yaml
   services:
     ollama:
       deploy:
         resources:
           limits:
             memory: 6G
   ```
4. Only load one model at a time in Ollama
5. Consider running ChromaDB on a separate machine if doing heavy RAG
