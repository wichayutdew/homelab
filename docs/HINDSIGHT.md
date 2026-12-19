# Hindsight Memory Server

## Pre-requisite

- Alpine VM in Proxmox with internet access. Start with **2 vCPUs and 4 GB RAM** for a personal memory bank. [Hindsight installation](https://hindsight.ai/oss/developer/installation#hardware)
- An [OpenRouter API key](https://openrouter.ai/settings/keys) with credit. Hindsight stores memories on the VM and sends text used for LLM calls to OpenRouter. [Hindsight model providers](https://hindsight.ai/oss/developer/models#openrouter)

## Steps

### 1. Install Docker on the Alpine VM

Run as root. Enable the `community` repository for your Alpine release if needed. [Alpine packages](https://pkgs.alpinelinux.org/packages?name=docker-cli-compose)

```sh
apk update
apk add docker docker-openrc docker-cli-compose curl openssl
rc-update add docker default
rc-service docker start
mkdir -p /opt/hindsight
cd /opt/hindsight
```

### 2. Save Compose and set the keys

Save the YAML at the end of this guide as `/opt/hindsight/docker-compose.yml`. It runs Hindsight 1.3.3 with a persistent PostgreSQL volume. [Hindsight configuration](https://hindsight.ai/oss/developer/configuration)

On the **Alpine VM**, run:

```sh
cd /opt/hindsight
openssl rand -hex 32  # API key for clients
openssl rand -hex 32  # UI key for dashboard login
(umask 077 && touch .env)
chmod 600 .env
vi .env
```

Each `openssl` command prints a different 64-character key. Paste the first into `HINDSIGHT_API_KEY` and the second into `HINDSIGHT_UI_KEY`. Use one line per key with no trailing `\`.

```dotenv
OPENROUTER_API_KEY=your_openrouter_key
HINDSIGHT_API_KEY=first_generated_key
HINDSIGHT_UI_KEY=second_generated_key
HINDSIGHT_MODEL=qwen/qwen3.8-flash
```

For DeepSeek, set `HINDSIGHT_MODEL=deepseek/deepseek-v4.1-flash`. [Qwen3.8 Flash](https://openrouter.ai/qwen/qwen3.8-flash) · [DeepSeek V4.1 Flash](https://openrouter.ai/deepseek/deepseek-v4.1-flash)

If Hindsight is already running, apply new keys with `docker compose up -d` from `/opt/hindsight`.

### 3. Start and test

```sh
docker compose config --quiet
docker compose up -d
curl -fsS http://127.0.0.1:8888/health
```

Once health succeeds, run on the VM from `/opt/hindsight`. Retain should return `"success": true` and recall should return **Alpine Lantern**. [Hindsight HTTP API](https://hindsight.ai/oss/api-reference)

```sh
KEY=$(sed -n 's/^HINDSIGHT_API_KEY=//p' .env)
URL=http://127.0.0.1:8888/v1/default/banks/home-smoke-test/memories
curl -fsS "$URL" -H "Authorization: Bearer $KEY" \
  -H 'Content-Type: application/json' \
  -d '{"items":[{"document_id":"setup-check","content":"The test notebook is called Alpine Lantern."}]}'
curl -fsS "$URL/recall" -H "Authorization: Bearer $KEY" \
  -H 'Content-Type: application/json' \
  -d '{"query":"What is the test notebook called?"}'
unset KEY
```

### 4. Connect over Tailscale (optional)

On the **Alpine VM** joined to your tailnet, use free HTTPS ports. [Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve)

```sh
tailscale serve status
tailscale serve --bg --https=443 http://127.0.0.1:9999
tailscale serve --bg --https=8443 http://127.0.0.1:8888
```

Open the UI URL on port 443 with `HINDSIGHT_UI_KEY`. Use the URL on port 8443 with `HINDSIGHT_API_KEY` for clients. Without Tailscale, run `ssh -N -L 9999:127.0.0.1:9999 -L 8888:127.0.0.1:8888 root@alpine-vm` on your Mac using the VM’s hostname or IP. Access both ports on your Mac’s localhost.

## Useful commands

- Startup or retain errors → `docker compose logs --tail=100 hindsight`.
- Switch models → edit `HINDSIGHT_MODEL` in `.env` and run `docker compose up -d`.
- Stop and keep memories → `docker compose down`. Adding `-v` deletes the database volume. [Docker Compose down](https://docs.docker.com/reference/cli/docker/compose/down/)

## Docker Compose YAML

```yaml
services:
  hindsight:
    image: images.hindsight.ai/hindsight:1.3.3
    restart: unless-stopped
    shm_size: 1g
    stop_grace_period: 75s
    ports:
      - "127.0.0.1:8888:8888"
      - "127.0.0.1:9999:9999"
    environment:
      HINDSIGHT_API_WORKER_ID: hindsight-home
      HINDSIGHT_API_LLM_PROVIDER: openrouter
      HINDSIGHT_API_LLM_MODEL: ${HINDSIGHT_MODEL:-qwen/qwen3.8-flash}
      HINDSIGHT_API_LLM_API_KEY: ${OPENROUTER_API_KEY:?Set OPENROUTER_API_KEY in .env}
      HINDSIGHT_API_TENANT_EXTENSION: hindsight_api.extensions.builtin.tenant:ApiKeyTenantExtension
      HINDSIGHT_API_TENANT_API_KEY: ${HINDSIGHT_API_KEY:?Set HINDSIGHT_API_KEY in .env}
      HINDSIGHT_CP_DATAPLANE_API_KEY: ${HINDSIGHT_API_KEY:?Set HINDSIGHT_API_KEY in .env}
      HINDSIGHT_CP_ACCESS_KEY: ${HINDSIGHT_UI_KEY:?Set HINDSIGHT_UI_KEY in .env}
    volumes:
      - hindsight-data:/home/hindsight/.pg0

volumes:
  hindsight-data:
```
