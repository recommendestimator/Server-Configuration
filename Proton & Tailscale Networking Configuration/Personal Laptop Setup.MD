# Proton VPN + Tailscale Configuration (Personal)
Documentation for running Tailscale & ProtonVPN side-by-side on a personal laptop.

Will use `systemd-networkd` for policy-based routing, & an interface-agnostic `ufw` kill-switch (works over Wi-Fi, Ethernet, etc.)


## Personal vs Server Laptop Configuration
While the underlying foundation (`NetworkManager` for physical links, `systemd-networkd` for `proton1`, and `ufw` for a default-deny kill-switch) is the same to the server setup, this setup assumes a personal laptop. As such, I'm assuming that such device will be moving between home Wi-Fi, Ethernet, and untrusted public networks. Therefore the following changes are done:

| Area | Server Laptop | Personal Laptop | Why |
| :--- | :--- | :--- | :--- |
| **`ufw` Interface Binding** | Pinned with `on <WIFI_OR_ETH_IFACE>` | **Interface-agnostic** (no `on <IFACE>`) | Keeps ProtonVPN & DHCP working seamlessly, when switching between Wi-Fi, Ethernet, and USB-C docks. |
| **Inbound LAN Rules** | Allows `<LAN_SUBNET>` (e.g., `192.168.1.0/24`) | **Omitted** (uses `41641/udp` for direct Tailscale peers) | Public Wi-Fi networks frequently reuse `192.168.1.0/24`. Therefore, omitting inbound LAN rules prevent exposing local ports on untrusted networks. |
| **DHCP Auto-DNS** | Disabled on static home connection | **Disabled on home Wi-Fi only** | Leaves new Wi-Fi connections (hotel/cafe Wi-Fi profiles) at default, so captive portals can resolve DNS when the kill-switch is temporarily paused. |
| **VPN IP Blocking** | Always-on tunnel | **Quick `vpn` bash toggle** | Allows temporarily pausing `proton1` & `ufw`'s outbound deny policy to sign into Wi-Fi connections that may block VPN IPs (ie. like Hotel captive portals). |

### Routing Priority
Once configured, `ip rule` (and `ip -6 rule`) should eval traffic as such:

| Priority | Match | Action / Table | Purpose |
| :--- | :--- | :--- | :--- |
| `5210` - `5250` | `fwmark 0x80000/0xff0000` | `main` / `default` / `unreachable` | `tailscaled` encrypted control, DERP, & peer transport. |
| `5270` | `all` | Table `52` | Tailnet traffic (`100.64.0.0/10`) routed via `tailscale0`. |
| `5900` | `all` (`suppress_prefixlength 0`) | `main` | Directly connected LAN subnets (ignores default gateway). |
| `6000` | `not fwmark 0x3e8` (`1000`) | Table `6000` (`proton1`) | All remaining IPv4 & IPv6 internet traffic, routed through ProtonVPN. |
| `32766` | `all` | `main` | Only ProtonVPN's outer WireGuard packets (`fwmark 1000`) should ever reach the default gateway. |

### Prereqs
- Ubuntu (or Debian-based distro) with `NetworkManager`, `systemd-resolved`, `tailscale`, and `ufw` installed.
- A brand-new Linux WireGuard configuration downloaded from your ProtonVPN dashboard (**do not reuse keys**).


## Setup
### 1: Configure `NetworkManager` and `systemd-networkd`
Instruct `NetworkManager` to ignore `proton*` interfaces, then enable `systemd-networkd` w/o boot delays:
```bash
sudo tee /etc/NetworkManager/conf.d/99-unmanaged-proton.conf <<'EOF'
[keyfile]
unmanaged-devices=interface-name:proton*
EOF

sudo systemctl reload NetworkManager
sudo systemctl enable --now systemd-networkd.service
sudo systemctl disable systemd-networkd-wait-online.service
```
Verify that your physical NICs and `tailscale0` remain unmanaged in `networkctl list`.

### 2: Configure ProtonVPN in `systemd-networkd`
#### Create the WireGuard Device (`/etc/systemd/network/50-proton1.netdev`)
Create the file with `root:systemd-network` ownership and `640` permissions so the private key is not world-readable:
```bash
sudo install -o root -g systemd-network -m 640 /dev/null /etc/systemd/network/50-proton1.netdev
sudo nano /etc/systemd/network/50-proton1.netdev

# In nano

[NetDev]
Name=proton1
Kind=wireguard

[WireGuard]
PrivateKey=<NEW_LAPTOP_PRIVATE_KEY>
FirewallMark=1000

[WireGuardPeer]
PublicKey=<PROTON_PUBLIC_KEY>
AllowedIPs=0.0.0.0/0
AllowedIPs=::/0
Endpoint=<PROTON_ENDPOINT_IP>:51820
PersistentKeepalive=25
```

#### Create the Routing & DNS Policy (`/etc/systemd/network/50-proton1.network`)
```bash
sudo nano /etc/systemd/network/50-proton1.network

# In nano

[Match]
Name=proton1

[Network]
Address=10.2.0.2/32
Address=2a07:b944::2:2/128
DNS=10.2.0.1
DNS=2a07:b944::2:1
DNSDefaultRoute=yes
Domains=~.

# Keep directly connected LAN subnets reachable (ignores 0.0.0.0/0 and ::/0)
[RoutingPolicyRule]
Family=both
Table=main
SuppressPrefixLength=0
Priority=5900

# Send all remaining non-Proton-transport traffic through table 6000
[RoutingPolicyRule]
Family=both
InvertRule=yes
FirewallMark=1000
Table=6000
Priority=6000

[Route]
Destination=0.0.0.0/0
Table=6000

[Route]
Destination=::/0
Table=6000
```

#### Start & Verify the Tunnel
```bash
sudo systemctl restart systemd-networkd
sleep 3

ip rule && ip -6 rule
curl -4 -w "\n" ifconfig.me                 # Should return ur protonVPN IPv4 exit IP.
curl -6 -w "\n" --max-time 5 ifconfig.me    # Should return ur protonVPN IPv6 exit IP.
tailscale ping <TAILSCALE_PEER_NAME>        # Should work
resolvectl status proton1                   # Should show `DNS Domain: ~.` and `Default Route: yes`
```


### 3: Disable DHCP Auto-DNS on Home Wi-Fi
Disable ISP-assigned DNS on your home Wi-Fi profile (leave future public Wi-Fi profiles at default, for compatibility reasons):
```bash
sudo nmcli connection modify "<HOME_WIFI_PROFILE>" ipv4.ignore-auto-dns yes ipv6.ignore-auto-dns yes
sudo nmcli connection up "<HOME_WIFI_PROFILE>"
resolvectl dns
```
Confirm your physical Wi-Fi interface lists no DNS servers, `tailscale0` retains MagicDNS, and `proton1` lists Proton's DNS servers.


### 4: Configure the `ufw` Kill-Switch (IFACE-Agnostic)
Ensure IPv6 filtering is enabled (`grep '^IPV6=' /etc/default/ufw` should return `IPV6=yes`).

#### Whitelist Tailscale's Transport Mark (IPv4 & IPv6)
Inside the `*filter` block, directly below the loopback output rule:

In `/etc/ufw/before.rules`:
```bash
# Allow Tailscale daemon encrypted transport (control, DERP, direct UDP)
-A ufw-before-output -m mark --mark 0x80000/0xff0000 -j ACCEPT
```

In `/etc/ufw/before6.rules`:
```bash
# Allow Tailscale daemon encrypted transport (IPv6)
-A ufw6-before-output -m mark --mark 0x80000/0xff0000 -j ACCEPT
```

#### Apply Allow Rules and Enforce Default-Deny
```bash
# Allow traffic inside Tailscale and ProtonVPN tunnels
sudo ufw allow in on tailscale0
sudo ufw allow out on tailscale0
sudo ufw allow out on proton1

# Proton outer WireGuard tunnel & DHCPv4 renewals
sudo ufw allow out to <PROTON_ENDPOINT_IP> port 51820 proto udp
sudo ufw allow out proto udp from any port 68 to any port 67

# Allow direct Tailscale peer connections w/o opening LAN ports
sudo ufw allow in to any port 41641 proto udp

# Enforce default-deny kill-switch
sudo ufw default deny incoming
sudo ufw default deny outgoing
sudo ufw enable
sudo ufw reload
```


### 5: Verification
#### Kill-Switch Drop Test
```bash
sudo networkctl down proton1

curl -4 --max-time 5 http://1.1.1.1
curl -6 --max-time 5 http://[2606:4700:4700::1111]
curl -6 --max-time 5 ifconfig.me
tailscale ping <TAILSCALE_PEER_NAME>
```
Expected results:
- Raw IPv4 and IPv6 curl requests time out (`curl: (28)`).
- Hostname lookup fails (`curl: (6)`), confirming no DNS leak.
- tailscale ping succeeds.

#### Boot Persistence
Bring `proton1` back up and verify boot persistence:
```bash
sudo networkctl up proton1

curl -4 -w "\n" ifconfig.me 
curl -6 -w "\n" --max-time 5 ifconfig.me
systemctl is-enabled systemd-networkd ufw tailscaled
```


### 6: Quick Toggle, to turn Off/On VPN (`~/.bashrc`)
Add this helper function to `~/.bashrc` (then run `source ~/.bashrc`) to pause/resume ProtonVPN + the `ufw` kill-switch for captive portals or sites that block VPN IPs:
```bash
vpn() {
    local iface
    iface=$(ip -4 route show default | awk '/default/ {print $5; exit}')

    case "$1" in
        down|off|pause)
            echo "Pausing VPN & UFW outbound policy..."
            sudo networkctl down proton1
            sudo ufw default allow outgoing
            if [ -n "$iface" ] && [ -z "$(resolvectl dns "$iface" | sed 's/^[^:]*://' | tr -d '[:space:]')" ]; then
                echo "No DHCP DNS on $iface — setting temporary DNS (1.1.1.1, 9.9.9.9)..."
                sudo resolvectl dns "$iface" 1.1.1.1 9.9.9.9
                sudo resolvectl domain "$iface" "~."
            fi
            sudo resolvectl flush-caches
            echo "VPN paused. Direct IPv4: $(curl -4 -s --max-time 5 ifconfig.me || echo 'unreachable')"
            ;;
        up|on|resume)
            echo "Enforcing UFW kill-switch & bringing up VPN..."
            if [ -n "$iface" ] && resolvectl dns "$iface" | grep -q "1.1.1.1 9.9.9.9"; then
                sudo resolvectl revert "$iface"
            fi
            sudo ufw default deny outgoing
            sudo networkctl up proton1
            sudo resolvectl flush-caches
            sleep 2
            echo "IPv4 Exit: $(curl -4 -s --max-time 5 ifconfig.me || echo 'unreachable')"
            ;;
        status)
            networkctl list | grep -E "LINK|proton1"
            sudo ufw status verbose | grep -E "Status:|Default:"
            resolvectl dns
            echo "IPv4 Exit: $(curl -4 -s --max-time 5 ifconfig.me || echo 'blocked/unreachable')"
            ;;
        *)
            echo "Usage: vpn {up|down|status}"
            return 1
            ;;
    esac
}
```
Usage:
- `vpn down`: Drops `proton1`, allows outbound traffic, and injects temporary DNS (`1.1.1.1, 9.9.9.9`) if the active interface has auto-DNS disabled (w/ the VPN off, having auto-DNS disabled will not allow you to use the internet properly).
- `vpn up`: Reverts any temporary DNS on the physical interface, re-enables the `ufw` outbound kill-switch, brings `proton1` back up, and prints your ProtonVPN IPv4 exit address.
- `vpn status`: Shows `proton1` link state, `ufw` default policy, active DNS servers per interface, and current IPv4 exit IP.



# Extra
## Caveats & Notes
- **PLEASE DONT REUSE A WG CONFIGURATION**.
- As w/ the server configuration, if **the configured Proton server goes down for maintenance, non-Tailscale internet traffic remains blocked** until you update Endpoint/PublicKey in `50-proton1.netdev` and update the `51820/udp` rule in `ufw`.
- As a more general property of wireguard itself, **the VPN will not work on areas that block `UDP 51820`** (ie. schools or work offices).