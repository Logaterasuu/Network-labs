# Static routing lab

## At a glance

- **Goal:** Make two machines in different networks reach each other through a Linux router.
- **Result:** Ping works in both directions. A TTL of 63 shows that the packets pass exactly one router.
- **Skills:** IP addressing, static and default routes, IP forwarding on Linux, reading routing tables, troubleshooting (NetworkManager overwriting addresses).
- **Tools:** VMware Workstation (LAN Segments), Ubuntu, `ip`, `ping`.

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

## Steps

### 1. Three VMs

Three full clones of one Ubuntu VM. I keep the original untouched as a "mother clone" for making new clones.

![VMware library with the three lab VMs](screenshots/01-vm-library.png)

### 2. LAN Segments and network cards

A VMware LAN Segment is a private network that exists only between the VMs connected to it. I made `intnet1` and `intnet2`. VM2 has two cards, one in each, because a router has to sit in both networks. The VMs have no internet access in a LAN Segment, which is fine for this lab.

![VM2 network adapter 1 on intnet1](screenshots/02-vm2-adapter1-intnet1.png)
![VM2 network adapter 2 on intnet2](screenshots/03-vm2-adapter2-intnet2.png)

### 3. IP addresses

I found the card names with `ip a` (on VM2 I matched the MAC addresses with the ones in VMware to see which card is on which network).

```bash
# VM1
sudo ip addr add 192.168.1.10/24 dev ens33
sudo ip link set ens33 up

# VM2: ens33 is on intnet1, ens37 is on intnet2
sudo ip addr add 192.168.1.20/24 dev ens33
sudo ip addr add 192.168.2.20/24 dev ens37
sudo ip link set ens33 up
sudo ip link set ens37 up

# VM3
sudo ip addr add 192.168.2.30/24 dev ens33
sudo ip link set ens33 up
```

Linux adds the route for a directly connected network by itself (`192.168.1.0/24 dev ens33 proto kernel scope link`), so I did not have to add any. VM2 reached VM1 with ping:

![VM2 with both addresses and a ping to VM1](screenshots/05-vm2-ip.png)

**Problem: the address kept disappearing.** Ubuntu kept showing "Connection failed", and sometimes the address I had set was gone. NetworkManager tries to get an address with DHCP, there is no DHCP server in a LAN Segment, and when it retries it can overwrite addresses set by hand. I stopped it on all three VMs and set the addresses again:

```bash
sudo systemctl stop NetworkManager
```

It starts again after a reboot, so this has to be repeated if a VM is restarted.

### 4. Enable forwarding on VM2

Linux does not pass packets between its network cards by default, so VM2 dropped anything not meant for itself. Turning on IP forwarding makes it a router:

```bash
cat /proc/sys/net/ipv4/ip_forward     # 0 = off
sudo sysctl -w net.ipv4.ip_forward=1
cat /proc/sys/net/ipv4/ip_forward     # 1 = on
```

![VM2 before and after enabling forwarding](screenshots/07-vm2-forwarding.png)

### 5. Default routes on VM1 and VM3

VM1 and VM3 only know their own network. A default route tells them to send everything else to VM2. The gateway has to be an address in their own network, so each points at VM2's address on its side.

```bash
# VM1
sudo ip route add default via 192.168.1.20

# VM3
sudo ip route add default via 192.168.2.20
```

![Routing table on VM1](screenshots/08-vm1-default-route.png)
![Routing table on VM3](screenshots/09-vm3-default-route.png)

### 6. Test with ping

```bash
ping -c 3 192.168.2.30     # on VM1
ping -c 3 192.168.1.10     # on VM3
```

![Ping from VM1 to VM3](screenshots/10-ping-vm1-to-vm3.png)
![Ping from VM3 to VM1](screenshots/11-ping-vm3-to-vm1.png)

## Result

Ping works in both directions with 0% packet loss. The `ttl` in the replies is 63, while a direct neighbour gave 64. Each router decreases the TTL by one, so this shows the packets passed through exactly one router, VM2.

A packet from VM1 to VM3 goes: VM1's default route sends it to VM2, VM2 looks up `192.168.2.30` and finds its connected route `192.168.2.0/24 dev ens37`, and sends it straight to VM3. The reply takes the same way back.

## What I learned

- A device only delivers directly inside its own network. Everything else goes to a gateway through the default route.
- IP forwarding is what turns a Linux machine into a router. It is not NAT.
- A ping needs a route in both directions.
- NetworkManager can overwrite addresses that are set by hand.
