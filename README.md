# Network labs

Projects from my networking course (YH IT security specialist programme). I use this repo to practise documenting my work and explaining my thinking as I set things up. The labs are built in my own virtual machines.

## Labs

| Lab | What it is | Status |
|---|---|---|
| [Static routing](Static-routing/) | Three VMs in VMware where one acts as a router between two networks. Static routes and IP forwarding, tested with ping. | Done |
| [Wireshark capture](Wireshark-capture/) | Capturing traffic on my own computer with Wireshark to see ARP, DHCP and the TCP handshake in real traffic. | In progress |
| [iBGP routing](iBGP-routing/) | Two routers that share their networks with each other using iBGP and FRRouting, so that two hosts can reach each other without manual routes on the routers. | Done |

## About this repo

- Each lab has its own folder with a README that walks through the steps, the commands I used and screenshots.
- Labs are added as I complete them, so the list above grows over time.
- Capture files (`.pcap`, `.pcapng`) are ignored by git, because they can contain private data. I add them on purpose only after checking them.

## Tools

VMware Workstation, Ubuntu, the Linux `ip` tools, FRRouting and Wireshark.
