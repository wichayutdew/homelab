# Hermes Agent + SearXNG search provider

## Pre-requisite

1. VM or LXC installed with either Debian or Ubuntu
2. tailscale install and authenticated
3. docker is installed


## Steps

1. create SearXNG provider 
```
    mkdir -p searxng && cd searxng
    curl -o settings.yml https://raw.githubusercontent.com/searxng/searxng/master/searxng/settings.yml
    sed -i "s/ultrasecretkey/$(openssl rand -hex 32)/g" settings.yml
```
2. create `docker-compose.yml` file
```
services:
  redis:
    image: docker.io/valkey/valkey:8-alpine
    container_name: redis
    command: valkey-server --save 30 1 --loglevel warning
    restart: unless-stopped
    volumes:
      - redis-data:/data

  searxng:
    image: docker.io/searxng/searxng:latest
    container_name: searxng
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./searxng:/etc/searxng:rw
    environment:
      - SEARXNG_BASE_URL=http://localhost:8080/
      - SEARXNG_REDIS_URL=redis://redis:6379/0
    depends_on:
      - redis

volumes:
  redis-data:
```
3. run `docker compose up -d` and get back to root `cd`
4. Init Hermes agent and following the guide
```
    apt update && apt install -y curl git xz-utils
    curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
    source ~/.bashrc
    hermes setup
```
5. Create login username/password
```
    ## Generate the password hash with command below
    docker run --rm -it nousresearch/hermes-agent python3 -c "from plugins.dashboard_auth.basic import hash_password; print(hash_password('${SOME_PASSWORD}'))"
```
6. put username/password into `.hermes/config.yaml`
```
dashboard:
  basic_auth:
    username: "${USERNAME}"
    password_hash: "${PASSWORD_HASH_ABOVE}"
```
7. Update hermes environment variable
```
GITHUB_TOKEN=<PAT token from github>
GIT_AUTHOR_NAME="Hermes Agent"
GIT_AUTHOR_EMAIL="hermes@example.com"
GIT_COMMITTER_NAME="Hermes Agent"
GIT_COMMITTER_EMAIL="hermes@example.com"
OBSIDIAN_VAULT_PATH=/notes
```
8. make hermes gateway run upon VM boot `vi /etc/systemd/system/hermes-gateway.service`
```
[Unit]
Description=Hermes Gateway Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root
ExecStart=/usr/local/bin/hermes gateway
Restart=always
RestartSec=10
Environment=PATH=/usr/local/bin:/usr/bin:/bin

[Install]
WantedBy=multi-user.target
```

9. make hermes dashboard run upon VM boot `vi /etc/systemd/system/hermes-dashboard.service`
```
[Unit]
Description=Hermes Dashboard Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root
xecStart=/usr/local/bin/hermes dashboard
Restart=always
RestartSec=10
Environment=PATH=/usr/local/bin:/usr/bin:/bin

[Install]
WantedBy=multi-user.target
```
9. Add into `systemctl`
```
systemctl daemon-reload
systemctl enable hermes-gateway hermes-dashboard
systemctl start hermes-gateway hermes-dashboard
```
10. Expose to tailscale `tailscale serve --bg --https=443 9119`

## Reference

[How to create Discord bot](https://youtu.be/mVHXwlSMQlQ?si=iBiCiVwXVr79_c1I)
