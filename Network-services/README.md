# Network services lab

> Work in progress. Sections are added as I build each part.

## At a glance

- **Goal:** Build a small client-server lab where a web server, a DNS server and a client talk to each other, and follow the traffic in Wireshark. The parts are a web server over HTTP and HTTPS, DNS and NTP.
- **Result so far:** Three Ubuntu Server VMs (`web`, `dns` and `client`) on an isolated lab network, each with a fixed IP address. The client reaches both servers with ping, and nginx is installed on `web`.
- **Skills:** Building an isolated lab network in VMware, fixed IP addresses with netplan, cloning VMs, testing with ping, Linux services.
- **Tools:** VMware Workstation, Ubuntu Server 26.04, netplan, nginx, `ping`.

## Topology

```
 web              dns              client
 192.168.50.10    192.168.50.11    192.168.50.20
     |                |                |
     +----------- VMnet1 (host-only), 192.168.50.0/24 -----------+
```

| Machine | Role | IP address |
|---|---|---|
| `web` | Web server (nginx) | 192.168.50.10/24 |
| `dns` | DNS server (added later) | 192.168.50.11/24 |
| `client` | Tests everything | 192.168.50.20/24 |

## Steps

### 1. Base server and clones

I used Ubuntu Server and not the desktop version, because it has no graphical interface, needs less memory, is closer to a real server and sends less background traffic into my captures. I made one base VM with the tools all three machines need (`curl`, `dig`, `tcpdump` and `open-vm-tools`), shut it down and cloned it three times. I named the clones after their roles and set the hostnames to match.

```
sudo hostnamectl set-hostname web
```

![The VMware library with the three lab VMs](screenshots/01-vm-library.png)

### 2. The lab network

I wanted the VMs on a network of their own, so the traffic is isolated and Wireshark can capture it on my computer without touching my real network. I used VMware's host-only network `VMnet1` with the subnet `192.168.50.0/24`, and turned off VMware's DHCP service, because I set every address myself.

![VMnet1 in the Virtual Network Editor](screenshots/02-virtual-network-editor.png)

### 3. Fixed IP addresses

On Ubuntu Server the network is set in a netplan file. The installer's file picks the network card by its MAC address, but a clone gets a new MAC, so the file did not match and the card had no IPv4 address. I replaced it with a config that picks the card by its name, `ens33`:

```
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.50.10/24
```

![The netplan config for web](screenshots/03-web-netplan-config.png)

I applied it with `sudo netplan try`, which rolls the change back after two minutes unless I confirm it, so a typo cannot lock me out. I did the same on `dns` and `client` with their own addresses, and checked each one with `ip -br a`.

![web with 192.168.50.10](screenshots/04-web-ip.png)
![dns with 192.168.50.11](screenshots/05-dns-ip.png)
![client with 192.168.50.20](screenshots/06-client-ip.png)

### 4. Testing the network

From `client` I pinged both servers. All packets came back, so the lab network works.

```
ping -c 3 192.168.50.10
ping -c 3 192.168.50.11
```

![Ping from client to web and dns](screenshots/07-ping-client-to-web-and-dns.png)

## What I learned

- A clone gets a new MAC address, so a network config that matches on MAC address stops working on the clone. Matching on the interface name works.
- `netplan try` applies a change with an automatic rollback, which is safer than `netplan apply` on a machine I can only reach through its own network.
- With DHCP turned off, every machine needs a fixed address, and the two servers and the client must be in the same subnet to reach each other.
- The IPv6 address of a network card is built from its MAC address, so I blurred it in the screenshots.

The capture files themselves are not in the repo.
