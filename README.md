# Network labs

Hands-on labs from my networking course (YH IT security specialist programme). Each lab is built in my own virtual machines or on my own network and documented with commands and screenshots.

## Skills shown in this repo

- **Routing:** static and default routes, IP forwarding, dynamic routing with iBGP
- **Network analysis:** packet capture and analysis with Wireshark (ARP, DHCP, TCP, HTTP, TLS, DNS, NTP)
- **Firewalling and segmentation:** LAN, DMZ and outside zones, nftables rules, connection tracking, testing with `nmap` and the firewall log
- **Network services:** web server with HTTPS (nginx, openssl), DNS (dnsmasq), time sync (chrony)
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
| [Network services](Network-services/) | A client-server lab on three Ubuntu Server VMs (web, DNS and client) on an isolated network: an nginx web server over HTTP and HTTPS, a DNS server with dnsmasq and a time server with chrony, each captured and analysed in Wireshark | Lab building, netplan, nginx, TLS, DNS, NTP, Wireshark |
| [Firewall and DMZ](Firewall-DMZ/) | Four VMs on three isolated networks (LAN, DMZ and outside) with a Linux router and nftables firewall in the middle, tested from every zone and checked in the log | Network segmentation, nftables, DMZ design, firewall testing with nmap |

Each lab starts with an **At a glance** summary of the goal, the result, the skills and the tools, followed by the steps with commands and screenshots.

## Notes

- The labs run in isolated virtual networks. Private details such as MAC addresses, public IP addresses and personal file paths are blurred or removed from the screenshots.
- More labs are added as I complete them.
