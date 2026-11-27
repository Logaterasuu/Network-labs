# iBGP routing lab

Four VMs in VMware: two hosts and two routers running FRRouting. The goal is that the hosts can reach each other without any static routes between their networks. The routers should learn the networks from each other with BGP instead. Both routers use the same AS number, which makes it iBGP.

Status: work in progress. The network and IP addressing are done, BGP is next.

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

## Next

- Turn on IP forwarding on both routers
- Default routes on the hosts
- Configure iBGP between the routers and advertise the host networks
- Ping from BGP-H1 to BGP-H2
