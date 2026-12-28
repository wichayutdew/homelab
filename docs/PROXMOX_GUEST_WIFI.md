# Proxmox guest internet over host Wi-Fi

LXC containers and VMs use virtual Ethernet on `vmbr1`.
Proxmox forwards and masquerades their traffic through its Wi-Fi interface.

```text
LXC or VM (10.77.0.x) -> vmbr1 (10.77.0.1) -> Proxmox NAT -> Wi-Fi -> router
```

## 1. Connect an LXC container
1. Open **Container → Network**, edit `eth0`, and set
- **Bridge** to `vmbr1`
- **IPv4** to **Static**
- **IPv4/CIDR** to `10.77.0.20/24`
- **Gateway** to `10.77.0.1`.
- Use a unique IP per guest. e.g `10.77.0.20`

2. Use **Container → DNS** if the guest needs a resolver,
- example `1.1.1.1` if reachable.

## 2. Connect a QEMU VM

1. Open the VM's **Hardware → Network Device → Edit**
- **Bridge** to `vmbr1`.

2. Set IPv4 **inside the guest OS**. `vi /etc/network/interfaces` and update
```ini
auto lo
iface lo inet loopback
iface lo inet6 loopback

auto eth0
iface eth0 inet static
    address 10.77.0.22/24 << select free address
    gateway 10.77.0.1
```

3. Set DNS **inside the guest**. Without a nameserver, IP connectivity can work while `apk` / `apt` still fail:
```bash
echo "nameserver 1.1.1.1" > /etc/resolv.conf
```

4. Apply the network config **inside the guest**:
```bash
rc-service networking restart
# or:
ifdown eth0; ifup eth0
```

5. Run these **inside the guest**:
```bash
ping -c 2 -W 2 10.77.0.1
curl --noproxy '*' -4 -I --max-time 5 http://1.1.1.1/
curl --noproxy '*' -4 -I --max-time 10 https://example.com/
```


# FAQ

## To access the subnet of VM and LXC under Proxmox network

```
sudo route -n add -host 10.77.0.24<subnet network> 192.168.1.10<proxmox host>
ssh root@10.77.0.24
```
