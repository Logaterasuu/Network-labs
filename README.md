# Network labs

Hands-on labs from my networking course (YH IT security specialist programme). Each lab is built in my own virtual machines or on my own network and documented with commands and screenshots.

## Skills shown in this repo

- **Routing:** static and default routes, IP forwarding, dynamic routing with iBGP
- **Network analysis:** packet capture and analysis with Wireshark (ARP, DHCP, TCP)
- **Linux networking:** `ip`, `sysctl`, `ping`, FRRouting (`vtysh`)
- **Lab building:** VMware Workstation, LAN Segments, labs with up to four VMs
- **Troubleshooting:** reading routing tables, finding why a ping fails, fixing addresses that disappear
- **Documentation and security awareness:** Git and GitHub, step-by-step READMEs, no private data in screenshots or captures

## Labs

| Lab | What I did | Main skills |
|---|---|---|
| [Static routing](Static-routing/) | Three VMs where one acts as a router between two networks, tested with ping | Static routes, IP forwarding, troubleshooting |
| [iBGP routing](iBGP-routing/) | Four VMs where two routers learn each other's networks with iBGP and FRRouting | BGP, FRRouting, multi-network design |
| [Wireshark capture](Wireshark-capture/) | Captured ARP, DHCP and a TCP handshake on my own network | Packet analysis, ARP, DHCP, TCP |
| [Network services](Network-services/) | In progress: a client-server lab on three Ubuntu Server VMs (web, DNS and client) on an isolated network. So far an nginx web server over HTTP and HTTPS, compared in Wireshark. DNS and NTP are added as I build them | Lab building, netplan, nginx, TLS certificates, Wireshark |

Each lab starts with an **At a glance** summary of the goal, the result, the skills and the tools, followed by the steps with commands and screenshots.

## Notes

- Capture files (`.pcap`, `.pcapng`) are ignored by git, because they can contain private data.
- More labs are added as I complete them.
