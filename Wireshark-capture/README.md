# Wireshark capture lab

My first time using Wireshark. I capture traffic on my own computer to see how ARP, DHCP and the TCP handshake look in real traffic.

Status: ARP and DHCP are done, the TCP handshake is next.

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

## Next

- TCP three-way handshake when opening a web page

I covered MAC addresses and my provider's DNS servers in the screenshots before uploading them. The capture files themselves are not in the repo.
