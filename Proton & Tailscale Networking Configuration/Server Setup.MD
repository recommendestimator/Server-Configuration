# Proton VPN + Tailscale Configuration (Server)
Documentation on how I setup the server to run both **Tailscale** and **Proton VPN** (keep all internet traffic encrypted, while still retaining access to logical LAN). Additionally, how I setup a kill-switch on server, in-case either VPNs ever goes down.

## Problem & Objective
Using the Proton VPN GUI (or the protonvpn-cli) alongside Tailscale causes issues on the server. Additionally, attempting to manually setup Proton VPN, via `wg-quick` and a `wg` config file, causes issues too (ip routing rules collisions w/ Tailscale). This is by design of Tailscale, but can be circumvented with the right design.

The idea behind this configuration is as follows: Use Linux's policy-based routing, managed by `systemd-networkd`, paired with a default-deny `ufw` killswitch.
1. `NetworkManager` continues managing physical interfaces (Wi-Fi / Ethernet).
2. `systemd-networkd` manages only the `proton*` WireGuard interface.
3. `ufw` drops all outbound traffic EXCEPT the following:
    - Packets going through `tailscale0`.
    - Packets going through `proton1`.
    - Packets marked by Tailscale's Tailscale's kernel-marked encrypted transport.
    - Proton's outer WireGuard UDP endpoint.
    - DHCPv4 renewals.
    - The LAN subnet.
        - This last one is optional. I kept it just so I can use shit like printers and whatnot.

### End-Result Routing Priority
By the end of this, running `ip rule` should give you smth like this:

| Priority | Match | Action / Table | Purpose |
| :--- | :--- | :--- | :--- |
| `5210`–`5250` | `fwmark 0x80000/0xff0000`         | `main` / `default` / `unreachable`    | `tailscaled`'s own encrypted control, DERP, & peer traffic. |
| `5270`        | `all`                             | Table `52`                            | Tailnet subnet traffic (`100.64.0.0/10`) routed via `tailscale0` |
| `5900`        | `all` (`suppress_prefixlength 0`) | `main`                                | LAN subnet(s) (ignores default gateway) |
| `6000`        | `not fwmark 0x3e8` (`1000`)       |      Table `6000` (`proton1`)         | All remaining IPv4 & IPv6 internet traffic, routed through ProtonVPN |
| `32766`       | `all`                             | `main`                                | Only ProtonVPN's outer WireGuard packets (`fwmark 1000`) should ever reach the physical NIC |

### Assumptions on Hardware/Software
No real assumptions about hardware.

- This is a Debian/Ubuntu-based walkthrough. Have `systemd-resolved`, `NetworkManager`, `tailscale`, and `ufw` installed.
- I use Proton VPN for my `wg` file, although realisitically I would suppose any VPN provider that allows you to make a `wg` conf should work for this.
- You can perform this setup over SSH, but I'd recommend that -- if you're doing so -- that you're at the least SSHing via the tailscale IP. Normal packets & your server's IP may change wildly throughout this walkthrough.
    - You may also just straight up lose connection to your server too.
    - Basically, be close to your server when doing this.

Before anything too, ID your active physical interface, `NetworkManager` connection profile name, and home LAN subnet (of the server machine, ofc):
```bash
nmcli device status
ip -4 route show dev <WIFI_OR_ETH_IFACE> proto kernel
ip rule
```


## 1: Config `systemd-networkd` with `NetworkManager`
### Make `NetworkManager` ignore `proton*` interfaces
**NOTE**: Because NetworkManager uses a "last file wins" load-order in `/etc/NetworkManager/conf.d/`, prepending `99-XXX.conf` to your `conf` file will ensure that it takes precedence over distro defaults. If you know you have no other configurations though, you can choose not to prepend that to the name:
``` bash
sudo tee /etc/NetworkManager/conf.d/99-unmanaged-proton.conf <<'EOF'
[keyfile]
unmanaged-devices=interface-name:proton*
EOF

sudo systemctl reload NetworkManager
```

### Enable `systemd-networkd` w/o boot delays
Since `NetworkManager` alr brings the physical link online, disable `systemd-networkd-wait-online.service` to prevent boot stalls. This also doubles to persist the configuration after reboot/crash:

```bash
sudo systemctl enable --now systemd-networkd.service
sudo systemctl disable systemd-networkd-wait-online.service
```

Confirm your physical interface and `tailscale0` still appear as unmanaged in `networkctl list`.


## 2: Config Proton VPN w/ `systemd-networkd`
### Make the WireGuard device (`/etc/systemd/network/50-proton1.netdev`)

Create the file with `root:systemd-network` ownership and `640` perms, so `systemd-networkd` can read the private key w/o exposing it to other potential users. 

Like with `.conf` files before, the `50-XXX.netdev` here is also here for sorting reasons of the `systemd-networkd`. The lower the value here, the higher the priority. You can choose to omit it if you'd like (not recommended if you alr have other `.conf` files). DON'T prepend a value over `70` however, as then the file will be overridden by most system defaults:
```bash
sudo install -o root -g systemd-network -m 640 /dev/null /etc/systemd/network/50-proton1.netdev
sudo nano /etc/systemd/network/50-proton1.netdev

# In nano

[NetDev]
Name=proton1
Kind=wireguard

[WireGuard]
PrivateKey=<PRIVATE_KEY>
FirewallMark=1000

[WireGuardPeer]
PublicKey=<PUBLIC_KEY>
AllowedIPs=0.0.0.0/0
AllowedIPs=::/0
Endpoint=<PROTON_IP>:<PROTON_PORT>
PersistentKeepalive=25
```

**Note**:
- Interface matching is case-sensitive. Since we previously configured a rule to ignore `interface-name:proton*` interfaces, make sure `Name=proton1` remains exactly `protonXXX`.
- If you wanna add multiple `AllowedIPs`, make a new line for each `AllowedIPs=XXX`.

### Create the routing & DNS policy (`/etc/systemd/network/50-proton1.network`)

Same name-sorting applies for `.network` files too (else this rule may get overriden):
```bash
[Match]
Name=proton1

[Network]
Address=10.2.0.2/32
Address=2a07:b944::2:2/128
DNS=10.2.0.1
DNS=2a07:b944::2:1
DNSDefaultRoute=yes
Domains=~.

# Keep directly connected LAN subnets reachable (ignores 0.0.0.0/0, ::/0)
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

Setting `Domains=~.` directs all non-Tailscale DNS lookups through `proton1`, while Tailscale retains its own MagicDNS split domains on `tailscale0`.

### Bring up & verify the tunnel
```bash
sudo systemctl restart systemd-networkd

networkctl list
nmcli device status

ip rule && ip -6 rule

sudo wg show proton1

ip route show table 6000 && ip -6 route show table 6000
```

Also verify some live-routing, before configuring the firewall:
```bash
curl -4 -w "\n" ifconfig.me                 # This should give ur VPN IPv4 address.
curl -6 -w "\n" --max-time 5 ifconfig.me    # This should give ur VPN IPv6 address.
tailscale ping <TAILSCALE_PEER_NAME>        # This should work.
resolvectl status proton1                   # Should be UP
```


## Prevent ISP DNS Leaks
If you're running your home-lab server on your personal home router (be it over Wi-Fi or Ethernet), make sure to now disable DHCP-assigned DNS on your active `NetworkManager` connection profile (replace `<CONNECTION_NAME>` with your Wi-Fi/Ethernet profile name):

```bash
sudo nmcli connection modify "<CONNECTION_NAME>" ipv4.ignore-auto-dns yes ipv6.ignore-auto-dns yes
sudo nmcli connection up "<CONNECTION_NAME>"
resolvectl dns  # The link associated w/ your Wi-Fi/Ethernet should now have NO value.
```

Confirm that your physical interface lists no DNS servers too, `tailscale0` keeps its MagicDNS servers, and `proton1` lists Proton's DNS servers.


## Configure the `ufw` Kill-Switch
**NOTE**: If done incorrectly, you may drop connection to your server. Follow this carefully.

### Whitelist Tailscale's transport mark (IPv4 & IPv6)
Tailscale marks all its packets with a kernel fwmark (`0x80000/0xff0000`). 
So, you should whitelist these packet, inside the `*filter` block, **directly** below the loopback rule—in both `/etc/ufw/before.rules` and `/etc/ufw/before6.rules`:

In `/etc/ufw/before.rules`:
```bash
...
# allow all on loopback
-A ufw-before-input -i lo -j ACCEPT
-A ufw-before-output -o lo -j ACCEPT

# INPUT RULE HERE
# Allow Tailscale daemon encrypted transport (control, DERP, direct UDP)
-A ufw-before-output -m mark --mark 0x80000/0xff0000 -j ACCEPT
...
```

In `/etc/ufw/before6.rules`:
```bash
...
# allow all on loopback
-A ufw6-before-input -i lo -j ACCEPT
-A ufw6-before-output -o lo -j ACCEPT

# INPUT RULE HERE
# Allow Tailscale daemon encrypted transport (IPv6)
-A ufw6-before-output -m mark --mark 0x80000/0xff0000 -j ACCEPT
...
```

Ensure `IPV6=yes` is set in `/etc/default/ufw`, then reload `ufw` (`sudo ufw reload`) to verify syntax.

### Add allow rules, before enforcing `default-deny`
Add the allow rules, before switching the outgoing policy to deny. This is to avoid cutting off active traffic mid-configuration:
```bash
# Allow all traffic inside Tailscale and ProtonVPN tunnels
sudo ufw allow in on tailscale0
sudo ufw allow out on tailscale0
sudo ufw allow out on proton1

# Allow ProtonVPN's outer encrypted WireGuard tunnel over the physical NIC
sudo ufw allow out on <WIFI_OR_ETH_IFACE> to <PROTON_ENDPOINT_IP> port 51820 proto udp

# Allow outbound DHCPv4 renewals
sudo ufw allow out on <WIFI_OR_ETH_IFACE> proto udp from any port 68 to any port 67

# Optional: Allow direct home LAN access (omit for stricter Tailscale-only access)
sudo ufw allow in on <WIFI_OR_ETH_IFACE> from <LAN_SUBNET>
sudo ufw allow out on <WIFI_OR_ETH_IFACE> to <LAN_SUBNET>

# Enforce default-deny killswitch
sudo ufw default deny incoming
sudo ufw default deny outgoing
sudo ufw reload
```

If you omit the LAN subnet rules, add `sudo ufw allow in on <WIFI_OR_ETH_IFACE> to any port 41641 proto udp`, so direct Tailscale peer connections still succeed.

Then, review your active firewall table with `sudo ufw status verbose`. The consequnce of this setup may result in some stale rules (typically old `ALLOW IN Anywhere` rules, automatically made by Tailscale), which you should remove, so that local services are only reachable over `tailscale0` (and your LAN subnet, if you want).


## Verification
### Killswitch drop test (IPv4, IPv6, and DNS)
Drop `proton1` temporarily, & verify that raw IPv4, raw IPv6, and DNS fail. Tailscale should be up for now:
```bash
sudo networkctl down proton1

curl -4 --max-time 5 http://1.1.1.1
curl -6 --max-time 5 http://[2606:4700:4700::1111]
curl -6 --max-time 5 ifconfig.me

tailscale ping <TAILSCALE_PEER_NAME>
```

Expected results:
- `curl -4` and `curl -6` to raw IPs time out (`curl: (28)`).
- Hostname lookup fails (`curl: (6)`), proving no ISP DNS leak.
- tailscale ping continues to reply normally.

Bring `proton1` back up & verify Proton egress returns:
```bash
sudo networkctl up proton1

curl -4 -w "\n" ifconfig.me
curl -6 -w "\n" --max-time 5 ifconfig.me
```

### Boot Persistence
```bash
systemctl is-enabled systemd-networkd ufw tailscaled
```

All three should report `enabled`. Reboot the host & confirm `networkctl list`, `curl -4 ifconfig.me`, and `tailscale ping <TAILSCALE_PEER_NAME>` all recover automatically.



# Extra
## Consequences (Caveats) of this Configuration
- **All non-`tailscaled` traffic is locked into Wi-Fi on this configuration**.
    - This is since I decided to bind all rules with `on <WIFI_OR_ETH_IFACE>`.
    - If you ever wanna change from Wi-Fi --> Ethernet in the future: Disable auto-DNS on the Ethernet `NetworkManager` profile & mirror the `ufw` outbound/LAN rules onto the Ethernet interface name.

- As this only configures for 1 endpoint, **if that endpoint goes down, world-wide-internet access for the machine will also go down** (`tailscale` traffic should still work).
    - To change ProtonVPN servers: Update `Endpoint` and `PublicKey` in `/etc/systemd/network/50-proton1.netdev`, restart `systemd-networkd`, and update the `ufw` `51820/udp` rule to match the new endpoint IP.

- Double-check that you don't any pre-existing `ufw` rules (may leak traffic if `proton1` drops).

- Only configure the LAN subnet rule on a trusted network. 

- If you ever decide to try to like connect to sites that block VPN IPs, you'll need to temporarily drop:
    - `proton1` 
    - switch `ufw`'s outgoing default to `allow`

- Disabling auto-DNS via `nmcli` **only applies per `NetworkManager` connection profile.** Joining a new Wi-Fi network will mak a new profile w/ DHCP DNS enabled by default for that connection.
    - `Domains=~.` on `proton1` & `ufw` default-deny still prevent ISP DNS leaks while the tunnel is active


## Troubleshooting
- Troubleshooting config errors: Check `journalctl -u systemd-networkd -n 50 --no-pager` for `.netdev` or `.network` syntax issues.


## References
This guide was heavily inspired by 
[Frederico Plotze's guide on setting up Tailscale & Proton VPN](https://dev.to/frdmp/using-tailscale-and-protonvpn-side-by-side-on-linux-i3j)
. He talks much more about how to config this in an Arch-Based distro, so check his guide out if you're using Arch!

If you're a nerd, and wanna learn more on how `.netdev` and `.network` works, check out their `man` pages (I'm posting up Debian-Ubuntu ones jfyi):
- [systemd.netdev(5)](https://man7.org/linux/man-pages/man5/systemd.netdev.5.html)
- [systemd.network(5)](https://man7.org/linux/man-pages/man5/systemd.network.5.html)