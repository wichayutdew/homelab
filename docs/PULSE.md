# Pulse

# Steps

1. run the script on proxmox host (It'll create LXC container for us)

```
export PULSE_VERSION=v6.4.1
curl -fsSLO "https://github.com/rcourtman/Pulse/releases/download/${PULSE_VERSION}/install.sh"
curl -fsSLO "https://github.com/rcourtman/Pulse/releases/download/${PULSE_VERSION}/install.sh.sshsig"
ssh-keygen -Y verify \
  -f <(printf '%s\n' 'pulse-installer namespaces="pulse-install" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMZd/DaH+BldzOkq1A8KVTcFk73nAyrE8aJOyf7i00jm pulse-installer') \
  -I pulse-installer \
  -n pulse-install \
  -s install.sh.sshsig < install.sh
bash install.sh --version "${PULSE_VERSION}"
rm -f install.sh install.sh.sshsig
```

# Reference

- [Official Guide](https://github.com/rcourtman/Pulse/blob/main/docs/INSTALL.md#-quick-start-recommended)

curl -fsSL 'http://192.168.1.200:7655/api/setup-script?backup_perms=true&host=http%3A%2F%2F192.168.1.10%3A8006&pulse_url=http%3A%2F%2F192.168.1.200%3A7655&type=pve' | { if [ "$(id -u)" -eq 0 ]; then PULSE_SETUP_TOKEN='3e4f2f91fe175c920dbb37b976984699' bash; elif command -v sudo >/dev/null 2>&1; then sudo env PULSE_SETUP_TOKEN='3e4f2f91fe175c920dbb37b976984699' bash; else echo "Root privileges required. Run as root (su -) and retry." >&2; exit 1; fi; }
