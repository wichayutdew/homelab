# Proxmox Host Wi-Fi connection

## Pre-requisite

```bash
apt update
apt install iw wpasupplicant
```

## 1. Identify the adapter and interface

```bash
iw dev
ip -br link
```

Example `iw dev` response

```
phy#0
        Interface wlx90de80535216 << wifi drive uuid
                ifindex 4
                wdev 0x1
                addr 90:de:80:53:52:16
                ssid Guess who it is_5G
                type managed
                channel 36 (5180 MHz), width: 80 MHz, center1: 5210 MHz
                txpower 20.00 dBm
                multicast TXQ:
                        qsz-byt qsz-pkt flows   drops   marks   overlmt hashcol tx-bytes        tx-packets
                        0       0       0       0       0       0       0       0               0
```

## 2. Join Wi-Fi while Ethernet still works

```bash
umask 077
vi /etc/wpa_supplicant/wpa_supplicant-<wifi drive uuid>.conf
```

```ini
network={
    ssid="YOUR_WIFI_NAME"
    psk="YOUR_WIFI_PASSWORD"
}
```

```bash
chmod 600 /etc/wpa_supplicant/wpa_supplicant-<wifi drive uuid>.conf
systemctl enable --now wpa_supplicant@<wifi drive uuid>.service
```

Wait a few seconds, then verify the SSID and carrier:

```bash
iw dev <wifi drive uuid> link
cat /sys/class/net/<wifi drive uuid>/carrier
```

use `systemctl restart wpa_supplicant@<wifi drive uuid>.service`

## 3. Move the host IP and internet route to Wi-Fi

Back up the file, then edit it from the physical Proxmox console.

```bash
cp -a /etc/network/interfaces "/root/interfaces.before-wifi.$(date +%Y%m%d-%H%M%S)"
vi /etc/network/interfaces
```

Move the `address` and `gateway` lines from `vmbr0` to the Wi-Fi stanza.
Keep the wired port on `vmbr0` so guests still using it can use Ethernet during migration.
Keep the loopback and Ethernet declarations and the `source` line. The example below includes `vmbr1` for LXC containers and VMs that will use the host's Wi-Fi. Put that block directly in `/etc/network/interfaces` before the `source` line. If `vmbr1` already exists, check its address and Wi-Fi NAT rule against the example and keep a single definition.

```ini
auto vmbr0
iface vmbr0 inet manual
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0

auto wlx90de80535216
iface wlx90de80535216 inet static
    address 192.168.1.10/24
    gateway 192.168.1.1

auto vmbr1
iface vmbr1 inet static
    address 10.77.0.1/24 << this is the subnet for wifi connextion
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    post-up sysctl -w net.ipv4.ip_forward=1
    post-up iptables -t nat -A POSTROUTING -s 10.77.0.0/24 -o <wifi drive uuid> -j MASQUERADE
    post-down iptables -t nat -D POSTROUTING -s 10.77.0.0/24 -o <wifi drive uuid> -j MASQUERADE

```

Apply and check from the physical console. Applying the change can drop SSH to the old wired connection.

```bash
ifreload -a
ip -br -4 addr
ip -4 route get 1.1.1.1
ping -c 1 -W 2 192.168.1.1
curl --noproxy '*' -4 -I --max-time 10 https://example.com/
```

If you configured `vmbr1`, run `ip -br -4 addr show vmbr1` and check for `10.77.0.1/24`. That is the gateway for guests on the bridge. Follow the [LXC and VM Wi-Fi guide](PROXMOX_GUEST_WIFI.md) for their IP settings and connectivity checks.

## FAQ

### How do I switch to another Wi-Fi network with the same adapter?

`vi /etc/wpa_supplicant/wpa_supplicant-<wifi drive uuid>.conf` and edit ssid and psk and `systemctl restart wpa_supplicant@<wifi drive uuid>.service`
