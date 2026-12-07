# Firewall and DMZ lab

> Four Ubuntu Server VMs on three isolated networks: a firewall that routes between a LAN, a DMZ with a web server and an outside network, with the rules tested from every zone.

## At a glance

- **Goal:** Build a segmented network where one Linux machine is the router and firewall between three zones, and prove with tests that only the intended traffic gets through.
- **Result:** `fw` routes between three zones and the nftables rules work as planned: `outside` reaches only the web server on ports 80 and 443, the LAN can reach the DMZ and the outside, and the DMZ cannot reach the LAN. Every rule was tested from every zone, and the dropped packets show up in the firewall log.
- **Skills:** Network segmentation (LAN, DMZ, outside), a Linux router with IP forwarding, firewall rules with nftables, static addressing with netplan, testing with `nmap`, `curl` and `ping`, reading firewall logs.
- **Tools:** VMware Workstation, Ubuntu Server, netplan, nftables, nginx, `nmap`, `curl`, `ping`.

## Topology

```
 outside                 fw (router + firewall)                web (DMZ)
 192.168.30.20 ---- 192.168.30.1 | 192.168.20.1 ---- 192.168.20.10
                                 |
                            192.168.10.1
                                 |
                          client (LAN)
                          192.168.10.20
```

| Machine | Role | Network | IP address |
|---|---|---|---|
| `fw` | Router and firewall, three network cards | VMnet2, VMnet3 and VMnet4 | 192.168.10.1, 192.168.20.1 and 192.168.30.1 (/24) |
| `client` | Machine in the LAN | VMnet2 (LAN) | 192.168.10.20/24 |
| `web` | Web server in the DMZ | VMnet3 (DMZ) | 192.168.20.10/24 |
| `outside` | Machine outside, used to test from the outside | VMnet4 (outside) | 192.168.30.20/24 |

| Traffic | Allowed |
|---|---|
| outside to `web` | Only TCP 80 and 443 |
| outside to the LAN | Nothing |
| LAN to the DMZ and the outside | Everything |
| DMZ to the LAN | Nothing |
| Replies to allowed connections | Yes |

## Steps

### 1. Build the network

All four machines are clones of one Ubuntu Server base VM ([VM library](screenshots/01-vm-library.png)). In VMware's Virtual Network Editor I added three host-only networks, `VMnet2` (LAN), `VMnet3` (DMZ) and `VMnet4` (outside), with DHCP turned off, so the traffic stays isolated from my real network ([networks](screenshots/02-virtual-network-editor.png)). Only `fw` has more than one network card, one on each network ([adapters](screenshots/03-fw-three-adapters.png)).

### 2. Make `fw` a router

Each card on `fw` gets a fixed address in its netplan file, with `.1` in every network because `fw` is the gateway of all three ([config](screenshots/04-fw-netplan-config.png), [addresses](screenshots/05-fw-ip-addresses.png)):

```
network:
  version: 2
  ethernets:
    ens33:
      addresses: [192.168.10.1/24]
    ens37:
      addresses: [192.168.20.1/24]
    ens38:
      addresses: [192.168.30.1/24]
```

A Linux machine does not pass packets between its cards by default. I turned on IP forwarding with `sudo sysctl -w net.ipv4.ip_forward=1` and made it permanent in `/etc/sysctl.d/99-forward.conf` ([check](screenshots/06-fw-ip-forwarding.png)).

The other machines get a fixed address and a default route that points to the `.1` address of `fw` in their own network, here for `web`:

```
    ens33:
      dhcp4: false
      addresses: [192.168.20.10/24]
      routes:
        - to: default
          via: 192.168.20.1
```

Screenshots: [client](screenshots/07-client-ip-and-route.png), [web](screenshots/08-web-ip-and-route.png), [outside](screenshots/09-outside-ip-and-route.png). A ping from `client` to `web` and `outside` works with a TTL of 63, one less than 64, which shows the packets pass through `fw` ([ping](screenshots/10-ping-client-to-web-and-outside.png)).

### 3. Baseline: what `outside` can reach with no firewall

Before writing any rules I tested from `outside`. The web server answers on port 80, but `outside` can also ping a machine in the LAN, which it should never reach. This is the problem the firewall has to fix.

![Baseline from outside: curl, ping to the LAN and nmap on web](screenshots/11-baseline-outside-reaches-everything.png)

### 4. The firewall rules

The rules are in `/etc/nftables.conf` on `fw`. Traffic that passes through the router is checked in the `forward` chain. The chain has the default policy `drop`: everything that is not explicitly allowed is blocked.

```
table inet filter {
  chain forward {
    type filter hook forward priority 0; policy drop;

    ct state established,related accept
    iifname "ens33" accept
    iifname "ens38" oifname "ens37" ip daddr 192.168.20.10 tcp dport { 80, 443 } accept

    log prefix "FW-DROP " limit rate 5/second
  }
}
```

(`input` and `output` have the policy `accept` and are in the full file.)

| Rule | What it does |
|---|---|
| `policy drop` | Blocks everything that no rule allows, such as the DMZ to the LAN and the outside to the LAN |
| `ct state established,related accept` | Lets replies to allowed connections come back, otherwise even allowed connections would break |
| `iifname "ens33" accept` | Everything from the LAN (`ens33`) may go anywhere |
| `iifname "ens38" ... tcp dport { 80, 443 } accept` | The outside (`ens38`) may reach only `web` in the DMZ (`ens37`), and only on TCP 80 and 443 |
| `log prefix "FW-DROP "` | Logs what is about to be dropped, limited to 5 per second |

I checked the syntax with `sudo nft -c -f /etc/nftables.conf`, loaded it with `sudo nft -f /etc/nftables.conf` and enabled the service with `sudo systemctl enable --now nftables` so the rules survive a reboot ([active ruleset](screenshots/12-fw-nftables-ruleset.png)).

### 5. Test from every zone

| From | Test | Expected | Result |
|---|---|---|---|
| outside | `curl` to `web` on port 80 | Allowed | `200 OK` |
| outside | `ping` to a machine in the LAN | Blocked | 100% packet loss |
| outside | `nmap` on `web`, ports 22, 80 and 443 | Only 80 reachable | 80 open, 22 filtered, 443 closed |
| LAN | `ping` and `curl` to `web` | Allowed | Both work ([screenshot](screenshots/14-client-tests.png)) |
| LAN | `ping` to `outside` | Allowed | Works |
| DMZ | `ping` to a machine in the LAN | Blocked | 100% packet loss ([screenshot](screenshots/15-web-tests.png)) |

The `nmap` result shows the difference between two states. Port 443 is `closed`: the firewall let the packet through and `web` answered with a refusal, because nginx does not listen on 443. Port 22 is `filtered`: the firewall dropped the packet, so nothing answered at all.

![Tests from outside](screenshots/13-outside-tests.png)

### 6. The log shows what was blocked

The `FW-DROP` lines on `fw` show each blocked packet with the interface it came in on and where it was going. They confirm that the firewall dropped the packets: `outside` was blocked when it tried to ping the LAN and to open SSH on the web server, and `web` was blocked when it tried to ping the LAN. The MAC addresses are blurred.

![FW-DROP lines in the firewall log](screenshots/16-fw-drop-log.png)

## Problems I ran into

- **`netplan try` said `Cannot find unique matching interface for ens33`.** The interface names were correct, and the cause was that the netplan file had not been saved when I ran the command. After saving it, `netplan try` worked.
- **`curl` to the web server failed with `Could not connect to server`.** I had switched the adapters of `web` and `outside` to NAT to install software and forgot to switch them back to their lab networks.
- **No Internet in an isolated lab.** To install `nginx` and `nmap` I switched a card to NAT for a moment, used DHCP for the install, and restored the static configuration from a backup of the netplan file.
- **Wrong hostname.** The clones still had the name of the base VM, so I set the names with `hostnamectl set-hostname` and ran `exec bash` to refresh the prompt.

## What I learned

- A router's firewall belongs in the `forward` chain, because the traffic passes through the machine. `input` and `output` are only for traffic to and from the firewall itself.
- A default policy of `drop` is safer than `accept`: new services stay blocked until I allow them on purpose.
- Replies need their own rule (`ct state established,related accept`), otherwise even allowed connections break.
- `nmap` shows the difference between `closed` (the host refused) and `filtered` (a firewall dropped the packet).
- A DMZ limits the damage if a public server is compromised, because it has no way into the LAN.
- Back up a working configuration before changing it, and test with `netplan try` and `nft -c` before applying.
