# esp32-wol

Wake-on-LAN panel for the home network, running on an [Olimex ESP32-POE-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/) with [ESPHome](https://esphome.io).

The board stays on, connected over Ethernet, and serves a password-protected web page at http://192.168.1.11 with one button per machine. Each button sends a Wake-on-LAN magic packet:

- **Wake homelab (silicon)**: Proxmox server, can be fully shut down
- **Wake workstation (carbon)**: must be suspended, not shut down, because a cold boot stops at the disk passphrase

It does not depend on any other machine at home. From outside, reach it through the router's WireGuard VPN. The page is plain HTTP, so never expose it with a port forward.

## Setup

Requires [uv](https://docs.astral.sh/uv/). `uvx` downloads ESPHome by itself (last built with 2026.12.3).

1. Create the credentials file and fill it in:

   ```bash
   cp secrets.yaml.example secrets.yaml
   ```

2. In `wol.yaml`, check the MAC addresses (`substitutions`) and the board's network settings (`manual_ip`). Reserve the same IP on the router.

## Flash

First time, over USB (the port may differ):

```bash
uvx --python 3.13 esphome run wol.yaml --device /dev/ttyUSB0
```

Later updates, over the network:

```bash
uvx --python 3.13 esphome run wol.yaml --device 192.168.1.11
```

Network updates use the `ota_password` already on the board. If you lose it, or change the IP and the board becomes unreachable, flash over USB.

Logs, over USB:

```bash
uvx --python 3.13 esphome logs wol.yaml --device /dev/ttyUSB0
```

## Target machines

Each machine needs Wake-on-LAN enabled in the BIOS (and ErP disabled) and on its wired network card. To check, with the right interface name:

```bash
sudo ethtool eno1 | grep Wake-on   # expected: "Wake-on: g"
```

## Add a machine

Add its MAC address under `substitutions` and a button under `button`, then flash:

```yaml
  - platform: wake_on_lan
    name: "Wake example"
    target_mac_address: ${example_mac}
```
