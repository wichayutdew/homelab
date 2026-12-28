# Alpine Linux VM

## Installation

1. Download `virtual` version `alpine-virt-....-x86-64.iso` of the OS from [Source](https://alpinelinux.org/downloads)
2. Upload the ISO file back into Proxmox's local storage
3. Create a VM inside Proxmox
4. Start the VM and then run `setup-alpine`
5. unmount CD/DVD from VM and run `reboot`
6. run `apk update`
7. Connect to Proxmox's montoring using `QEMU Guest Agent`
8. add edge server for package download `vi /etc/apk/repositories` and add `@edge https://dl-cdn.alpinelinux.org/alpine/edge/community`
9. run `apk add tailscale@edge docker docker-cli-compose`
10. add [SSH auth](SSH_AUTH.md)

## Manual network over vmbr1

During `setup-alpine`, when not using DHCP. Bridge must be `vmbr1` — see [guest Wi-Fi](PROXMOX_GUEST_WIFI.md).

1. When asking whether to do manual edit type `y` and edit the file as below
```ini
auto lo
iface lo inet loopback
iface lo inet6 loopback

auto eth0
iface eth0 inet static
    address 10.77.0.22/24 << select free address
    gateway 10.77.0.1
```
2. DNS domain name → leave blank (Enter)
3. DNS nameserver(s) → `1.1.1.1` << enter only the IP, not the word `nameserver`

## Useful command

    ```bash
        rc-update add <service> default ## Add service to auto run on boot
        rc-service <service> start      ## Start that certain service right away
        rc-status                       ## List all OpenRC setup
        setup-apkrepos -f               ## Finding the fastest APK mirror
        vi /etc/ssh/sshd_config (PermitRootLogin yes || prohibit-password) && service sshd restart ## Adjusting root user authentication
    ```

# Reference

- [Step-by-step guide](https://vormox.com/blog/how-to-create-an-alpine-linux-vm-in-proxmox-ve-step-by-step-guide)
