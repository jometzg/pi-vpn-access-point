# Raspberry Pi Trixie: WireGuard + Wi-Fi AP Gateway

This document consolidates the full setup, testing, troubleshooting, and rollback guidance for a Raspberry Pi (Pi2 Model B) running Raspberry Pi OS Trixie.

## Target outcome

- WireGuard client interface: piclient2
- Wi-Fi AP interface: wlan0
- AP SSID: PiClient
- AP password: pleaseletmein
- Ethernet uplink interface: eth0
- AP clients can:
  - Access the internet via eth0
  - Access VPN subnet resources via WireGuard
- Management is done over SSH on Ethernet for safety

## Safety first

- Always run this over Ethernet SSH, not over Wi-Fi.
- If possible, keep a second SSH session open while changing networking.
- Take snapshots before changes:

```bash
ip -br addr
ip route
nmcli device status
sudo wg show
```

## Phase 1: WireGuard setup

### 1) Install packages

```bash
sudo apt update
sudo apt install -y wireguard wireguard-tools openresolv
```

Why openresolv: `wg-quick` calls `resolvconf`; without it, tunnel startup fails.

### 2) Install config

Place your config at:

- /etc/wireguard/piclient2.conf

Examples:

```bash
# From another machine to Pi
scp piclient2.conf pi@<pi-ip>:/home/pi/piclient2.conf
sudo mv /home/pi/piclient2.conf /etc/wireguard/piclient2.conf
```

### 3) Lock permissions

```bash
sudo chmod 600 /etc/wireguard/piclient2.conf
```

### 4) Bring up and verify

```bash
sudo wg-quick up piclient2
sudo wg show
ip addr show piclient2
```

### 5) Avoid route hijack

In `/etc/wireguard/piclient2.conf`, use subnet-only `AllowedIPs` for this design (not full-tunnel):

```ini
AllowedIPs = 10.203.35.0/24
```

Do not use `0.0.0.0/0` unless you intentionally want full-tunnel behavior.

### 6) Enable on boot

```bash
sudo systemctl enable wg-quick@piclient2
sudo systemctl start wg-quick@piclient2
sudo systemctl status wg-quick@piclient2 --no-pager
```

## Phase 2: Create AP with NetworkManager

### 1) Prepare wlan0

```bash
sudo rfkill unblock wifi
sudo nmcli radio wifi on
sudo nmcli device set wlan0 managed yes
sudo systemctl restart NetworkManager
```

### 2) Create hotspot

```bash
sudo nmcli connection down Hotspot 2>/dev/null || true
sudo nmcli connection delete Hotspot 2>/dev/null || true
sudo nmcli device wifi hotspot ifname wlan0 ssid "PiClient" password "pleaseletmein"
```

### 3) Set AP mode

```bash
sudo nmcli connection modify Hotspot ipv4.method shared
sudo nmcli connection modify Hotspot ipv6.method ignore
sudo nmcli connection down Hotspot
sudo nmcli connection up Hotspot
```

Note: On newer NetworkManager versions, `ipv4.dns` may be rejected when `ipv4.method=shared`. That is expected.

### 4) Verify AP

```bash
nmcli device status
nmcli connection show --active
ip -br addr show wlan0
nmcli connection show Hotspot | egrep 'ipv4.method|ipv6.method'
```

Expected: wlan0 is connected to `Hotspot`, usually with `10.42.0.1/24`.

## Phase 3: Forwarding and NAT

### 1) Install firewall tools (if missing)

```bash
sudo apt update
sudo apt install -y iptables iptables-persistent
```

### 2) Enable IPv4 forwarding

```bash
sudo sysctl -w net.ipv4.ip_forward=1
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-forward.conf
```

### 3) Internet path (wlan0 -> eth0)

```bash
sudo iptables -t nat -A POSTROUTING -s 10.42.0.0/24 -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

### 4) VPN path (wlan0 <-> piclient2)

```bash
sudo iptables -A FORWARD -i wlan0 -o piclient2 -d 10.203.35.0/24 -j ACCEPT
sudo iptables -A FORWARD -i piclient2 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

### 5) Optional VPN NAT for AP clients

Use this if the VPN server does not have a return route to `10.42.0.0/24`:

```bash
sudo iptables -t nat -A POSTROUTING -s 10.42.0.0/24 -o piclient2 -j MASQUERADE
```

### 6) Persist firewall

```bash
sudo netfilter-persistent save
```

## Phase 4: Validation checklist

### On Pi

```bash
ip route
sudo wg show
sysctl net.ipv4.ip_forward
sudo iptables -t nat -S
sudo iptables -S FORWARD
```

Expected:

- Default route via eth0 gateway
- WireGuard handshake/peer visible
- `net.ipv4.ip_forward = 1`
- NAT rule for `10.42.0.0/24` out eth0
- FORWARD rules for eth0 and piclient2 paths

### On AP client

1. Connect to SSID `PiClient`
2. Confirm DHCP lease in `10.42.0.x`
3. Ping `1.1.1.1`
4. Open a website
5. Ping a VPN subnet host, for example `10.203.35.1`

## Troubleshooting quick map

### wg-quick fails: resolvconf missing

```bash
sudo apt install -y openresolv
```

### Hotspot exists but clients have no internet

Check:

```bash
sysctl net.ipv4.ip_forward
sudo iptables -t nat -S
sudo iptables -S FORWARD
```

### Client has internet but no VPN subnet

- Confirm FORWARD rules to piclient2 exist
- Confirm WireGuard `AllowedIPs` includes VPN subnet
- Add optional NAT-to-WG rule if VPN server lacks return route

### DNS fails only

If client can ping `1.1.1.1` but cannot resolve names, this is DNS-specific. With `ipv4.method=shared`, let NetworkManager manage DNS, or add targeted dnsmasq overrides.

### Notes on iptables messages

- `Bad rule (does a matching rule exist in that chain?)` during `iptables -C` checks is expected when the rule is not present yet.
- If followed by `|| iptables -A ...`, the add step should succeed.

## One-shot setup script

Save as `setup-pi-ap-wg.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

WG_IF="piclient2"
WG_CONF_DEST="/etc/wireguard/${WG_IF}.conf"
WG_CONF_SOURCE="${WG_CONF_SOURCE:-}"
SSID="PiClient"
WIFI_PASS="pleaseletmein"
WAN_IF="eth0"
WIFI_IF="wlan0"
AP_IP_CIDR="10.42.0.1/24"
AP_SUBNET_CIDR="10.42.0.0/24"
VPN_SUBNET_CIDR="10.203.35.0/24"
ENFORCE_SPLIT_TUNNEL="${ENFORCE_SPLIT_TUNNEL:-yes}"
NAT_TO_WG="${NAT_TO_WG:-yes}"

log() { echo; echo "==> $*"; }

iptables_add_once() {
  local table="$1"; shift
  local rule=("$@")
  if [[ "$table" == "filter" ]]; then
    sudo iptables -C "${rule[@]}" 2>/dev/null || sudo iptables -A "${rule[@]}"
  else
    sudo iptables -t "$table" -C "${rule[@]}" 2>/dev/null || sudo iptables -t "$table" -A "${rule[@]}"
  fi
}

for c in nmcli wg wg-quick iptables sysctl; do
  command -v "$c" >/dev/null 2>&1 || { echo "Missing command: $c"; exit 1; }
done

log "Installing packages"
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y \
  wireguard wireguard-tools openresolv \
  network-manager iptables iptables-persistent

if [[ -n "$WG_CONF_SOURCE" ]]; then
  log "Copying WireGuard config"
  sudo cp "$WG_CONF_SOURCE" "$WG_CONF_DEST"
fi

if [[ ! -f "$WG_CONF_DEST" ]]; then
  echo "WireGuard config not found at $WG_CONF_DEST"
  echo 'Run with: sudo WG_CONF_SOURCE="/home/pi/piclient2.conf" ./setup-pi-ap-wg.sh'
  exit 1
fi

sudo chmod 600 "$WG_CONF_DEST"

if [[ "$ENFORCE_SPLIT_TUNNEL" == "yes" ]]; then
  sudo sed -i -E "s|^[[:space:]]*AllowedIPs[[:space:]]*=.*|AllowedIPs = ${VPN_SUBNET_CIDR}|g" "$WG_CONF_DEST"
fi

sudo systemctl enable "wg-quick@${WG_IF}"
sudo systemctl restart "wg-quick@${WG_IF}"

sudo rfkill unblock wifi || true
sudo nmcli radio wifi on || true
sudo nmcli device set "$WIFI_IF" managed yes || true
sudo systemctl restart NetworkManager

sudo nmcli connection down Hotspot 2>/dev/null || true
sudo nmcli connection delete Hotspot 2>/dev/null || true
sudo nmcli device wifi hotspot ifname "$WIFI_IF" ssid "$SSID" password "$WIFI_PASS"
sudo nmcli connection modify Hotspot ipv4.method shared
sudo nmcli connection modify Hotspot ipv4.addresses "$AP_IP_CIDR"
sudo nmcli connection modify Hotspot ipv6.method ignore
sudo nmcli connection down Hotspot 2>/dev/null || true
sudo nmcli connection up Hotspot

echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf >/dev/null
sudo sysctl -p /etc/sysctl.d/99-forward.conf >/dev/null

iptables_add_once nat POSTROUTING -s "$AP_SUBNET_CIDR" -o "$WAN_IF" -j MASQUERADE
iptables_add_once filter FORWARD -i "$WIFI_IF" -o "$WAN_IF" -j ACCEPT
iptables_add_once filter FORWARD -i "$WAN_IF" -o "$WIFI_IF" -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables_add_once filter FORWARD -i "$WIFI_IF" -o "$WG_IF" -d "$VPN_SUBNET_CIDR" -j ACCEPT
iptables_add_once filter FORWARD -i "$WG_IF" -o "$WIFI_IF" -m state --state RELATED,ESTABLISHED -j ACCEPT

if [[ "$NAT_TO_WG" == "yes" ]]; then
  iptables_add_once nat POSTROUTING -s "$AP_SUBNET_CIDR" -o "$WG_IF" -j MASQUERADE
fi

sudo netfilter-persistent save

echo
nmcli device status || true
echo
sudo wg show || true
echo
ip route || true
echo
sysctl net.ipv4.ip_forward || true
echo
sudo iptables -t nat -S || true
echo
sudo iptables -S FORWARD || true
```

Run:

```bash
chmod +x setup-pi-ap-wg.sh
sudo ./setup-pi-ap-wg.sh
```

Or with explicit config source:

```bash
sudo WG_CONF_SOURCE="/home/pi/piclient2.conf" ./setup-pi-ap-wg.sh
```

## Strict rollback script

Save as `rollback-strict.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

WG_IF="${WG_IF:-piclient2}"
WIFI_IF="${WIFI_IF:-wlan0}"
REMOVE_WG_CONF="${REMOVE_WG_CONF:-no}"
WG_CONF="/etc/wireguard/${WG_IF}.conf"

log() { echo; echo "==> $*"; }

log "Stopping/disabling WireGuard service"
sudo systemctl stop "wg-quick@${WG_IF}" 2>/dev/null || true
sudo systemctl disable "wg-quick@${WG_IF}" 2>/dev/null || true
sudo wg-quick down "${WG_IF}" 2>/dev/null || true
sudo ip link del "${WG_IF}" 2>/dev/null || true

if [[ "${REMOVE_WG_CONF}" == "yes" ]]; then
  log "Removing WireGuard config file"
  sudo rm -f "${WG_CONF}"
fi

log "Removing hotspot and PiClient profiles"
sudo nmcli connection down Hotspot 2>/dev/null || true
sudo nmcli connection delete Hotspot 2>/dev/null || true

while IFS= read -r c; do
  ssid="$(nmcli -g 802-11-wireless.ssid connection show "$c" 2>/dev/null || true)"
  if [[ "${ssid}" == "PiClient" ]]; then
    sudo nmcli connection down "$c" 2>/dev/null || true
    sudo nmcli connection delete "$c" 2>/dev/null || true
  fi
done < <(nmcli -t -f NAME,TYPE connection show | awk -F: '$2=="802-11-wireless"{print $1}')

log "Resetting wlan0 managed mode"
sudo rfkill unblock wifi || true
sudo nmcli device set "${WIFI_IF}" managed yes || true

log "Disabling IPv4 forwarding"
sudo rm -f /etc/sysctl.d/99-forward.conf
sudo sysctl -w net.ipv4.ip_forward=0 >/dev/null || true

log "Strict iptables reset"
sudo iptables -F || true
sudo iptables -X || true
sudo iptables -t nat -F || true
sudo iptables -t nat -X || true
sudo iptables -t mangle -F || true
sudo iptables -t mangle -X || true
sudo iptables -t raw -F || true
sudo iptables -t raw -X || true
sudo iptables -t security -F || true
sudo iptables -t security -X || true

sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT

sudo rm -f /etc/iptables/rules.v4 /etc/iptables/rules.v6
if command -v netfilter-persistent >/dev/null 2>&1; then
  sudo netfilter-persistent save
fi

sudo systemctl restart NetworkManager

echo
nmcli device status || true
echo
sudo wg show || true
echo
ip route || true
echo
sudo iptables -S || true
echo
sudo iptables -t nat -S || true
echo
sysctl net.ipv4.ip_forward || true

echo
echo "Strict rollback complete."
```

Run:

```bash
chmod +x rollback-strict.sh
sudo ./rollback-strict.sh
```

Also remove WG config file:

```bash
sudo REMOVE_WG_CONF=yes ./rollback-strict.sh
```

## Post-reboot verification

After a reboot, validate:

```bash
nmcli device status
nmcli connection show --active
sudo systemctl status wg-quick@piclient2 --no-pager
ip route
sudo wg show
```

Then test from a client connected to `PiClient`.
