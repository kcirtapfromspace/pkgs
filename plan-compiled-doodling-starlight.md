# Plan: Flash RPi5 with Kernel 6.19-rc7 and Join Talos Cluster

## Overview
Flash the newly built Talos image (kernel 6.19-rc7, 4K pages) to the RPi5 SD card and join the existing Talos cluster on 192.168.150.x network.

## Prerequisites
- Image ready at `/tmp/metal-arm64-619.raw`
- UART connection via picocom for debugging
- SD card mounted (likely /dev/disk9 based on previous context)
- Existing Talos cluster running v1.12.1

## Steps

### 1. Identify SD Card Device
```bash
diskutil list
```
Confirm the SD card device (e.g., /dev/disk9).

### 2. Unmount SD Card
```bash
diskutil unmountDisk /dev/disk9
```

### 3. Flash Image
```bash
sudo dd if=/tmp/metal-arm64-619.raw of=/dev/rdisk9 bs=4m status=progress
```

### 4. Eject and Insert into RPi5
```bash
diskutil eject /dev/disk9
```

### 5. Monitor Boot via UART
Connect picocom to watch boot sequence:
```bash
picocom -b 115200 /dev/tty.usbserial-XXXX
```

Watch for:
- U-Boot loading
- Kernel boot messages (should show `6.19.0-rc7-talos`)
- Network interface initialization (eth0/end0)
- DHCP assignment or static IP

### 6. Verify Networking
From UART console or once IP is visible:
- Check if NIC light is active
- Look for IP address in boot logs
- Confirm network reachability

### 7. Apply Machine Config
Once networking is confirmed, apply the machine config from the control plane:
```bash
talosctl apply-config --insecure --nodes <rpi5-ip> --file <machine-config.yaml>
```

Or generate a new config if needed:
```bash
talosctl gen config <cluster-name> https://<control-plane-ip>:6443
```

### 8. Verify Cluster Join
```bash
talosctl --nodes <rpi5-ip> get members
kubectl get nodes
```

## Success Criteria
- [ ] RPi5 boots with kernel 6.19.0-rc7-talos
- [ ] NIC light active, IP address assigned
- [ ] No shadow bind mount errors in logs
- [ ] Node joins Talos cluster successfully
- [ ] kubelet starts and node becomes Ready

## Fallback
If networking still fails with kernel 6.19:
- Check UART logs for STMMAC/RP1 driver errors
- Proceed to P0 #2: Build with downstream RPi kernel
