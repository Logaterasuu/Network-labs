# iBGP routing lab

## At a glance

- **Goal:** Let two hosts reach each other without static routes between their networks. The two routers learn the networks from each other with iBGP, so both use the same AS number.
- **Result:** The BGP session is established, each router has learned the other network (`proto bgp`), and ping works between the hosts. A TTL of 62 shows that the packets pass two routers.
- **Skills:** Dynamic routing with BGP (iBGP, AS numbers), configuring FRRouting in `vtysh`, designing a four-VM lab with three separate networks, verifying with `show bgp summary` and the routing table.
- **Tools:** VMware Workstation, Ubuntu, FRRouting, `ip`, `ping`.

## Topology

```
BGP-H1              BGP-R1                  BGP-R2              BGP-H2
192.168.1.10/24     192.168.1.20/24         10.0.0.30/24        192.168.2.40/24
                    10.0.0.20/24            192.168.2.30/24
     |                |        |             |        |              |
     +---- intnet1 ---+        +-- intnet2 --+        +--- intnet3 --+
```

| Machine | Network cards | IP address(es) | Network |
|---|---|---|---|
| BGP-H1 | 1 | 192.168.1.10/24 | intnet1 |
| BGP-R1 | 2 | 192.168.1.20/24 and 10.0.0.20/24 | intnet1 and intnet2 |
| BGP-R2 | 2 | 10.0.0.30/24 and 192.168.2.30/24 | intnet2 and intnet3 |
| BGP-H2 | 1 | 192.168.2.40/24 | intnet3 |

## Steps

### 1. FRRouting

FRRouting is the routing software that runs BGP on the routers. I installed it on the mother clone before cloning, so every VM has it. In `/etc/frr/daemons` I set `bgpd=yes` and restarted the service, then checked that the `bgpd` daemon was running.

![FRR installed with bgpd running](screenshots/01-frr-installed.png)

### 2. Four VMs

Four full clones of the mother clone, each in its own folder.

![VMware library with the four lab VMs](screenshots/02-vm-library.png)

### 3. LAN Segments and network cards

This time there are three LAN Segments: `intnet1`, `intnet2` and `intnet3`. The routers have two cards each, one on each side, and the hosts have one. `intnet2` is the link between the two routers.

BGP-R1, adapter 1 on `intnet1` and adapter 2 on `intnet2`:

![BGP-R1 adapter 1 on intnet1](screenshots/03a-bgp-r1-adapter1.png)
![BGP-R1 adapter 2 on intnet2](screenshots/03b-bgp-r1-adapter2.png)

BGP-R2, adapter 1 on `intnet2` and adapter 2 on `intnet3`:

![BGP-R2 adapter 1 on intnet2](screenshots/04a-bgp-r2-adapter1.png)
![BGP-R2 adapter 2 on intnet3](screenshots/04b-bgp-r2-adapter2.png)

### 4. IP addresses

First I stopped NetworkManager on all four VMs, since it overwrites addresses that are set by hand (the same problem as in the static routing lab):

```bash
sudo systemctl stop NetworkManager
```

Then I set the addresses with `ip addr add` and `ip link set ... up`, for example on BGP-R1 (`ens33` is on `intnet1` and `ens37` is on `intnet2`):

```bash
sudo ip addr add 192.168.1.20/24 dev ens33
sudo ip addr add 10.0.0.20/24 dev ens37
sudo ip link set ens33 up
sudo ip link set ens37 up
```

Both routers have their two connected networks in the routing table:

![BGP-R1 addresses and routes](screenshots/05-bgp-r1-ip.png)
![BGP-R2 addresses and routes](screenshots/06-bgp-r2-ip.png)

### 5. Test the link between the routers

```bash
ping -c 3 10.0.0.30     # on BGP-R1
```

The `ttl` is 64, so the routers are direct neighbours with no router in between.

![Ping from BGP-R1 to BGP-R2](screenshots/07-ping-between-routers.png)

### 6. Forwarding and default routes

The routers need IP forwarding turned on, otherwise they drop packets that are not meant for themselves:

```bash
cat /proc/sys/net/ipv4/ip_forward     # 0 = off
sudo sysctl -w net.ipv4.ip_forward=1
cat /proc/sys/net/ipv4/ip_forward     # 1 = on
```

![Forwarding turned on](screenshots/08-ip-forwarding.png)

The hosts only know their own network, so each gets a default route to the router on its side:

```bash
# BGP-H1
sudo ip route add default via 192.168.1.20

# BGP-H2
sudo ip route add default via 192.168.2.30
```

![Routing table on BGP-H1](screenshots/09-host-default-routes.png)
![Routing table on BGP-H2](screenshots/09b-host-default-route-h2.png)

Each router can now ping its own host:

![Ping from BGP-R1 to BGP-H1](screenshots/10-ping-router-to-host.png)

At this point BGP-H1 cannot reach BGP-H2. BGP-H1 sends the packet to BGP-R1 through its default route, but BGP-R1 has no route to `192.168.2.0/24`, so the ping fails. That is the problem BGP solves.

### 7. Configure iBGP

Both routers use the same AS number, `65001` (from the private range), which makes the session iBGP. Each router points at the other one as its neighbour and announces the network it is directly connected to. This is BGP-R1, and BGP-R2 is the same with `10.0.0.30` as router-id, `10.0.0.20` as neighbour and `network 192.168.2.0/24`.

```
sudo vtysh
configure terminal
router bgp 65001
 bgp router-id 10.0.0.20
 neighbor 10.0.0.30 remote-as 65001
 address-family ipv4 unicast
  network 192.168.1.0/24
 exit-address-family
end
write memory
```

![BGP configuration on BGP-R1](screenshots/11-bgp-config.png)

### 8. Check the BGP session

`show bgp summary` shows the neighbour with an uptime and `PfxRcd 1`, so the session is up and BGP-R1 learned one prefix from BGP-R2.

![BGP summary on BGP-R1](screenshots/12-bgp-summary.png)

BGP-R1 now has a route to `192.168.2.0/24` that I did not add myself. It says `proto bgp`:

![Routing table on BGP-R1 with a BGP route](screenshots/13-bgp-routes.png)

### 9. Test between the hosts

```bash
ping -c 3 192.168.2.40     # on BGP-H1
```

![Ping from BGP-H1 to BGP-H2](screenshots/14-ping-h1-to-h2.png)

## Result

Ping works from BGP-H1 to BGP-H2 with 0% packet loss and `ttl=62`. A direct neighbour gave 64, and each router lowers the TTL by one, so the packets passed through two routers, BGP-R1 and BGP-R2.

A packet from BGP-H1 to BGP-H2 goes: BGP-H1's default route sends it to BGP-R1, BGP-R1 uses the route it learned with BGP (`192.168.2.0/24 via 10.0.0.30`) and sends it to BGP-R2, and BGP-R2 delivers it on its connected network. The reply goes the same way back, since BGP-R2 learned `192.168.1.0/24` from BGP-R1.

## What I learned

- BGP does not share whole routing tables. Each router announces the networks it chooses to announce, and the neighbour learns routes from that.
- When both routers have the same AS number the session is iBGP.
- The `network` command announces a network the router already has, for example a connected one.
- Hosts still need a default route. BGP only runs between the routers.
- Without BGP the first router did not know the other network, so the ping failed even though forwarding was on.
