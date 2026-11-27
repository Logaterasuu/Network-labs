# Static routing lab

A beginner lab from my networking course: three virtual machines, where one acts as a router between two separate networks.

## Goal

Make VM1 and VM3, which sit in different networks, able to reach each other by sending their traffic through VM2. When `ping` works in both directions, the lab is done.

## Topology

```
VM1                      VM2 (router)                    VM3
192.168.1.10/24          192.168.1.20/24                 192.168.2.30/24
     |                   192.168.2.20/24                      |
     |                    |           |                       |
     +----- intnet1 ------+           +------ intnet2 --------+
```

| Machine | Network cards | IP address(es) | Network |
|---|---|---|---|
| VM1 | 1 | 192.168.1.10/24 | intnet1 |
| VM2 | 2 | 192.168.1.20/24 and 192.168.2.20/24 | intnet1 and intnet2 |
| VM3 | 1 | 192.168.2.30/24 | intnet2 |

`intnet1` and `intnet2` are LAN Segments in VMware Workstation: private virtual networks that exist only between the VMs connected to them. A VM on a LAN Segment has no internet access.

## Concepts used in this lab

**Why VM1 and VM3 cannot talk directly.** They are in different networks (192.168.1.0/24 and 192.168.2.0/24). A device only delivers directly to addresses in its own network. Everything else must be handed to a router.

**Router.** VM2 has one network card in each network, so it can receive a packet from one side and send it out on the other. By default Linux does not forward packets between its network cards, so forwarding has to be switched on (`net.ipv4.ip_forward=1`).

**Connected route.** When an interface gets an IP address, Linux automatically adds a route for that network, for example `192.168.1.0/24 dev eth0`. There is no `via`, because the network is directly attached and the device delivers the packet itself.

**Default route.** VM1 and VM3 know only their own network. A default route (`default via <gateway>`) says "send everything else to this router". The gateway must be an address inside the machine's own network, so VM1 uses VM2's address 192.168.1.20 and VM3 uses VM2's address 192.168.2.20.

**`via` and `dev`.** `via` is the next hop (the router that receives the packet). `dev` is the machine's own interface that the packet leaves through.

**Both directions.** A ping needs a route there and a route back. That is why VM1 and VM3 both need a default route, and why both are tested.

## Steps

Tick the boxes when done, and add a short note and a screenshot for each step.

- [x] 1. Create three VMs (full clones of one Ubuntu VM) and name them VM1, VM2 and VM3
- [x] 2. Create LAN Segments `intnet1` and `intnet2` and connect the network cards as in the table above
- [ ] 3. Set the IP addresses
- [ ] 4. Enable forwarding on VM2
- [ ] 5. Add a default route on VM1 and on VM3
- [ ] 6. Test with ping in both directions

### Step 1: Three VMs

I made three full clones of one Ubuntu VM and named them VM1, VM2 and VM3. I keep the original as an untouched "mother clone" that I only use for making new clones, so I can always start over from a clean machine. A full clone is an independent copy, so a change in one VM does not affect the others.

![VMware library with the three lab VMs and the untouched mother clone](screenshots/01-vm-library.png)

### Step 2: LAN Segments and network cards

I created two LAN Segments in VMware, `intnet1` and `intnet2`, and connected the network cards as in the table above:

- VM1 has one card on `intnet1`.
- VM3 has one card on `intnet2`.
- VM2 has two cards: the first on `intnet1` and the second on `intnet2`.

VM2 needs two network cards because it is the router. A router must sit in both networks to receive a packet from one side and send it out on the other. Without it, `intnet1` and `intnet2` would be two separate networks with no connection between them.

Once the cards are in a LAN Segment the VMs have no internet access. The segments are private networks that exist only between the VMs, and they are not connected to the host computer's network. That is fine for this lab, because the goal is only for VM1 and VM3 to reach each other.

VM2, first network card on `intnet1`:

![VM2 network adapter 1 on intnet1](screenshots/02-vm2-adapter1-intnet1.png)

VM2, second network card on `intnet2`:

![VM2 network adapter 2 on intnet2](screenshots/03-vm2-adapter2-intnet2.png)

### Commands (plan)

First find the interface names with `ip a` (they can be `ens33`, `ens160`, `eth0` and so on). In the commands below, `<iface>` is the name of the interface that belongs to that network.

```bash
# VM1
sudo ip addr add 192.168.1.10/24 dev <iface>
sudo ip link set <iface> up
sudo ip route add default via 192.168.1.20

# VM2 (router): one address per card
sudo ip addr add 192.168.1.20/24 dev <iface-intnet1>
sudo ip addr add 192.168.2.20/24 dev <iface-intnet2>
sudo ip link set <iface-intnet1> up
sudo ip link set <iface-intnet2> up
sudo sysctl -w net.ipv4.ip_forward=1

# VM3
sudo ip addr add 192.168.2.30/24 dev <iface>
sudo ip link set <iface> up
sudo ip route add default via 192.168.2.20
```

Settings made with `ip addr add`, `ip route add` and `sysctl -w` are temporary and disappear after a reboot.

### Checking

```bash
ip a              # does the interface have the right address?
ip route          # are the connected route and the default route there?
ping 192.168.2.30 # from VM1
ping 192.168.1.10 # from VM3
```

## Result

_To fill in after the test: the ping output from VM1 and VM3 and the routing tables (`ip route`) from all three machines. Add screenshots in the `screenshots` folder._

## What I learned

_To fill in with my own words, and what was difficult or went wrong._
