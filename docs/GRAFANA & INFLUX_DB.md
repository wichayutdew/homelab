# Grafana & InfluxDB

## Pre-requisite

1. VM or LXC installed
2. tailscale install and authenticated
3. docker is installed

## Steps

1. `mkdir -p /opt/monitoring && cd /opt/monitoring`
2. create `docker-compose.yml`

```
services:
  influxdb:
    image: influxdb:1.8
    container_name: influxdb
    restart: unless-stopped
    ports:
      - "8086:8086"
      - "8089:8089/udp"
    environment:
      - INFLUXDB_DB=proxmox
      - INFLUXDB_HTTP_AUTH_ENABLED=false
      - INFLUXDB_UDP_ENABLED=true
      - INFLUXDB_UDP_BIND_ADDRESS=:8089
      - INFLUXDB_UDP_DATABASE=proxmox
    volumes:
      - influxdb-data:/var/lib/influxdb

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      - influxdb
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_ADMIN_USERNAME}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
    volumes:
      - grafana-data:/var/lib/grafana
```
3. create `.env` file
```
GRAFANA_ADMIN_USERNAME = ""
GRAFANA_ADMIN_PASSWORD = ""
```
4. `docker compose up -d`
5. `tailscale serve --bg 3000` to host grafana UI
6. access `<VM_IP>:8086` to create Influx DB token for proxmox to pass it's data to


# Reference
[Proxmox connection to Influx DB](https://www.starwindsoftware.com/blog/proxmox-monitoring-influxdb-grafana/)
