# Wireshark capture lab

## At a glance

- **Goal:** Use Wireshark for the first time and see how ARP, DHCP and the TCP handshake look in real traffic on my own network.
- **Result:** Captured and explained an ARP request and reply, the four DHCP steps (Discover, Offer, Request, ACK) and a TCP three-way handshake.
- **Skills:** Packet analysis, display filters, reading a packet layer by layer (Ethernet, IP, UDP/TCP), ARP, DHCP, TCP, and removing sensitive data (MAC addresses, DNS servers) from screenshots before publishing.
- **Tools:** Wireshark, Npcap, Windows Command Prompt (`arp`, `ipconfig`, `ping`).

## Setup

I installed Wireshark (with Npcap, which lets it capture packets) and captured on my wired `Ethernet` card. The other cards in the list are virtual, so they have no real traffic.

![The list of network cards in Wireshark](screenshots/01-wireshark-interfaces.png)

My first capture was on a virtual Wi-Fi Direct card and showed no packets, so I switched to `Ethernet`.

## 1. ARP

I wanted to see how my computer finds the router's MAC address. I cleared its ARP table, so it had to ask again, and then pinged the router. Clearing the table needs a Command Prompt started as administrator.

```
arp -d *
ping -n 1 192.168.0.1
```

With the display filter `arp` I could see the question and the answer. My computer asks everyone in the network who has `192.168.0.1` (a broadcast), and the router answers directly to me.

![ARP request and reply](screenshots/02-arp-request-reply.png)

Opening the request shows why it is a broadcast: the destination is `ff:ff:ff:ff:ff:ff` and the target MAC is all zeros, because the MAC address is what I am asking for.

![The ARP request opened up in Wireshark](screenshots/03-arp-request-details.png)

## 2. DHCP

I wanted to see how my computer gets its IP address, so I released the address and asked for a new one while capturing.

```
ipconfig /release
ipconfig /renew
```

With the display filter `dhcp` I could see the four steps of DHCP (Discover, Offer, Request, ACK) after the release.

![DHCP release and the four DORA packets](screenshots/04-dhcp-dora.png)

The Offer from the router contains everything my computer needs to get online: the address, subnet mask, default gateway, DNS servers and how long it may keep the address (1 hour).

![The DHCP Offer opened up in Wireshark](screenshots/05-dhcp-offer-details.png)

## 3. TCP handshake

I wanted to see how a TCP connection starts, so I opened a web page while capturing. The display filter `tcp.flags.syn==1` shows only the first packets of connections. To see all three steps together I picked one connection and used right-click, Conversation Filter, TCP.

My computer sends a `SYN` to the server, the server answers `SYN, ACK`, and my computer confirms with `ACK`. After that the connection is open, and the encrypted web traffic starts. The port is 443, which is HTTPS.

![The TCP handshake: SYN, SYN-ACK, ACK](screenshots/06-tcp-handshake.png)

## What I learned

- ARP ties an IP address to a MAC address. The request is a broadcast because the computer does not know the MAC yet, and the reply goes straight back.
- DHCP gives much more than an address: also the subnet mask, the default gateway, the DNS servers and a lease time. It starts from `0.0.0.0` and broadcast, because the computer has no address yet.
- In TCP, `Seq` is the number of the first byte in a packet and `Ack` is the next byte that is expected. A SYN counts as one byte, which is why the first answer has `Ack=1`.
- A display filter only hides packets in the list, so a filter like `tcp.flags.syn==1` can hide part of a handshake. Conversation Filter shows the whole connection.
- A capture can contain private data, so I blurred MAC addresses and DNS servers before uploading the screenshots.

The capture files themselves are not in the repo.
