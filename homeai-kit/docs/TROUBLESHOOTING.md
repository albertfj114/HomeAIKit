# HomeAI Kit — Troubleshooting

## Common Issues

### Open WebUI shows "connection refused" or takes 15-20 minutes to start

**Cause:** On first run, Open WebUI runs 30+ database migrations and downloads a sentence-transformer embedding model (~90 MB). On machines with 2-4 cores, this can take 15-20 minutes. This is a one-time cost — subsequent starts are fast (~30 seconds).

**Fix:** Just wait. Check progress with:
```bash
docker logs -f homeai-open-webui
```

You'll see migration messages like `Running upgrade ...`. Once you see `Uvicorn running on http://0.0.0.0:8080`, it's ready. If the container keeps restarting, check memory — Open WebUI needs ~750 MB of RAM.

### "No models available" in Open WebUI

**Cause:** Ollama hasn't finished downloading a model yet.

**Fix:**
```bash
# Check if a model is installed:
docker exec homeai-ollama ollama list

# If empty, pull one:
./scripts/pull-models.sh llama3.2:3b

# Watch the download progress:
docker logs -f homeai-ollama
```

### Container won't start — port already in use

**Cause:** Another service is using the same port.

**Fix:** Check what's using the port, then change it in `.env`:
```bash
# Find what's on port 8080:
sudo lsof -i :8080
# or
sudo ss -tlnp | grep 8080

# Change the port in .env:
SEARXNG_PORT=8081
```

Then restart: `docker compose down && docker compose up -d`

### ChromaDB health check failing

**Cause:** ChromaDB uses the v2 API. Old health check URLs won't work.

**Fix:** The correct health check endpoint is:
```bash
curl http://localhost:8000/api/v2/heartbeat
```

If using token auth, include the header:
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:8000/api/v2/heartbeat
```

### n8n shows "Bad gateway" or can't connect to PostgreSQL

**Cause:** PostgreSQL hasn't finished starting, or the password doesn't match.

**Fix:**
```bash
# Check PostgreSQL is running:
docker exec homeai-postgres pg_isready

# Check the logs:
docker logs homeai-postgres
docker logs homeai-n8n

# Verify password matches in .env:
grep POSTGRES_PASSWORD .env
```

If you changed the password after first run, you need to reset the PostgreSQL data:
```bash
docker compose down
docker volume rm homeai-kit_postgres_data   # WARNING: deletes n8n data
docker compose up -d
```

### SearXNG returns no results

**Cause:** Some search engines may be blocked or rate-limited from your IP.

**Fix:**
1. Try a different search query to confirm
2. Check SearXNG logs: `docker logs homeai-searxng`
3. Access SearXNG directly at http://localhost:8080 and test
4. Some ISPs block automated searches — try a VPN if needed

### LibreTranslate takes forever to start

**Cause:** On first run, LibreTranslate downloads language models (~500 MB per language).

**Fix:** This is normal. Check progress:
```bash
docker logs -f homeai-libretranslate
```

To reduce startup time, limit languages in `.env`:
```bash
LT_LOAD_ONLY=en,es    # Only English and Spanish
```

### Open WebUI shows "Connection refused" to Ollama

**Cause:** Ollama container hasn't finished starting.

**Fix:**
```bash
# Check Ollama is healthy:
docker compose ps ollama

# Check logs:
docker logs homeai-ollama

# Test the API directly:
curl http://localhost:11434/api/tags
```

### Docker Compose "network homeai-net not found"

**Cause:** You're running a modular stack without creating the shared network.

**Fix:**
```bash
docker network create homeai-net
```

### Permission denied on volume mounts (Synology)

**Fix:**
```bash
sudo chown -R 1026:100 /volume1/docker/homeai/
```

Replace `1026` with your actual UID (`id -u`).

### Ollama is extremely slow

**Cause:** CPU-only inference on a low-power processor.

**Fix:**
- Use smaller models: `llama3.2:3b` instead of `llama3.1:7b`
- Check CPU usage: `docker stats homeai-ollama`
- Ensure nothing else is consuming CPU
- See [HARDWARE.md](HARDWARE.md) for performance expectations

## Useful Commands

```bash
# View all container status
docker compose ps

# View logs for a specific service
docker compose logs -f <service>    # e.g., docker compose logs -f n8n

# Restart a single service
docker compose restart <service>

# Stop everything (preserves data)
docker compose down

# Stop everything and delete data (DESTRUCTIVE)
docker compose down -v

# Check resource usage
docker stats

# List Ollama models
docker exec homeai-ollama ollama list

# Enter a container shell
docker exec -it homeai-ollama /bin/bash
```

## Getting Help

If you're stuck:
1. Check the logs: `docker compose logs <service>`
2. Verify your `.env` file has all required values
3. Try stopping and restarting: `docker compose down && docker compose up -d`
4. Email support@homeaikit.com with your issue and the output of `docker compose ps`
