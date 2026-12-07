# Firewall and DMZ lab

> Four Ubuntu Server VMs on three isolated networks: a firewall that routes between a LAN, a DMZ with a web server and an outside network, with the rules tested from every zone.

> **Work in progress.** The network is built and the firewall rules are next. This README grows as I complete each step.

## At a glance

- **Goal:** Build a segmented network where one Linux machine is the router and firewall between three zones, and prove with tests that only the intended traffic gets through.
- **Result:** (to be completed when the rules are tested)
- **Skills:** Network segmentation (LAN, DMZ, outside), a Linux router with IP forwarding, firewall rules with nftables, static addressing with netplan, testing and troubleshooting.
- **Tools:** VMware Workstation, Ubuntu Server, netplan, nftables, `ping`, `curl`, `nmap`, Wireshark.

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
| `outside` | Machine outside the network, used to test from the outside | VMnet4 (outside) | 192.168.30.20/24 |

The plan for the rules is that `outside` can reach only the web server on ports 80 and 443, the LAN can reach the DMZ and the outside, and the DMZ cannot start connections into the LAN.

## Steps

### 1. Build the lab

I used Ubuntu Server for all four machines and made them as clones of my mother clone, one VM per role ([VM library](screenshots/01-vm-library.png)).

In VMware's Virtual Network Editor I added three host-only networks, `VMnet2` (LAN, `192.168.10.0/24`), `VMnet3` (DMZ, `192.168.20.0/24`) and `VMnet4` (outside, `192.168.30.0/24`), with VMware's DHCP turned off so every machine gets a fixed address. The traffic stays isolated from my real network.

![The three new networks in the Virtual Network Editor](screenshots/02-virtual-network-editor.png)

`fw` is the only machine with more than one network card. It has three, one on each network, and that is what makes it the point where all traffic between the zones passes. The other three machines each have one card on their own network.

![fw with three network adapters](screenshots/03-fw-three-adapters.png)

### 2. The router: IP addresses and forwarding on `fw`

Each network card gets a fixed address in the netplan file, with `.1` as the last number in every network, because `fw` is the gateway of all three. There is no gateway line on `fw` itself, since it is the gateway. The file picks each card by its name:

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

I applied it with `sudo netplan try` and checked the result with `ip -br a` ([config](screenshots/04-fw-netplan-config.png), [addresses](screenshots/05-fw-ip-addresses.png)).

A Linux machine does not pass packets between its network cards by default, so `fw` would drop everything that is not addressed to itself. Turning on IP forwarding makes it route. I enabled it with `sudo sysctl -w net.ipv4.ip_forward=1` and made it permanent by putting `net.ipv4.ip_forward=1` in `/etc/sysctl.d/99-forward.conf`.

![IP forwarding enabled on fw](screenshots/06-fw-ip-forwarding.png)

### 3. The other three machines

`client`, `web` and `outside` each get a fixed address in their own network and a default route that points to `fw`. The gateway is always the `.1` address of `fw` on the machine's own network, because a machine can only use a gateway that sits on its own network. Here for `web`:

```
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [192.168.20.10/24]
      routes:
        - to: default
          via: 192.168.20.1
```

I checked each machine with `ip -br a` and `ip route`. The default route shows `proto static` and `via` the address of `fw` ([client](screenshots/07-client-ip-and-route.png), [web](screenshots/08-web-ip-and-route.png), [outside](screenshots/09-outside-ip-and-route.png)).

### 4. Test the routing before any firewall

With forwarding on and no rules yet, `fw` should pass everything. From `client` I pinged `web` in the DMZ and `outside`, and both answered with no packet loss.

![Ping from client to web and to outside](screenshots/10-ping-client-to-web-and-outside.png)

The TTL is 63 and not 64, because the packets passed one router (`fw`) on the way and each router lowers it by one. This is also my baseline: later, when the rules block traffic, I can compare against this.
