# Pi Hole

## Pre-requisite

1. VM or LXC installed
2. tailscale install and authenticated
3. docker is installed

## Steps

1. create directory `mkdir -p /opt/pihole && cd /opt/pihole`
2. clone immich docker-compose file
```
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"
    environment:
      TZ: "Asia/Bangkok"
      FTLCONF_webserver_api_password: "${ADMIN_PASSWORD}"
      FTLCONF_LOCAL_IPV4: "<THIS VM IP>"
    volumes:
      - './etc-pihole:/etc/pihole'
      - './etc-dnsmasq.d:/etc/dnsmasq.d'
    restart: unless-stopped
```
3. add `.env` file
```
ADMIN_PASSWORD=<Random password>
```
4. `docker compose up -d`
5. Add pihole IP to DNS
![Update DNS](../resources/UPDATE_DNS.png)

![Use Static IP](../resources/USE_STATIC_IP.png)



## Steps for using proxmox host as a proxy to pi-hole over wifi
1. Update Proxmox host to carry over the network over DNS to pi-hole
```
mkdir -p /etc/dnsmasq.d
cat > /etc/dnsmasq.d/pihole-forwarder.conf <<'EOF'
listen-address=192.168.1.10
bind-dynamic
no-resolv
server=10.77.0.24 << pi-hole address
EOF

apt install dnsmasq
systemctl restart dnsmasq
ss -luntp '( sport = :53 )'
```
2. Update the Router's primary DNS server to `192.168.1.10` <Proxmox host>
