# Network services lab

> Work in progress. Sections are added as I build each part.

## At a glance

- **Goal:** Build a small client-server lab where a web server, a DNS server and a client talk to each other, and follow the traffic in Wireshark. The parts are a web server over HTTP and HTTPS, DNS and NTP.
- **Result so far:** Three Ubuntu Server VMs (`web`, `dns` and `client`) on an isolated lab network, each with a fixed IP address. `web` serves a page with nginx over HTTP and over HTTPS (self-signed certificate), and I captured both in Wireshark to compare plain text with encrypted traffic.
- **Skills:** Building an isolated lab network in VMware, fixed IP addresses with netplan, cloning VMs, testing with ping and curl, Linux services, TLS certificates with openssl, packet analysis in Wireshark.
- **Tools:** VMware Workstation, Ubuntu Server 26.04, netplan, nginx, openssl, `ping`, `curl`, `ss`, Wireshark.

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

### 5. The web server over HTTP

nginx is installed on `web`. I checked which ports it listens on with `ss`. The flags are `t` for TCP, `l` for listening, `n` for numeric and `p` for the process name, and `sudo` is needed to see the process.

```
sudo ss -tlnp
```

![Listening ports on web](screenshots/08-ss-listening-ports.png)

Port 80 is open on all addresses (`0.0.0.0`), so other machines can reach it. From `client` I fetched the page with curl:

```
curl http://192.168.50.10
```

![curl from client to web](screenshots/09-curl-client-to-web.png)

### 6. Capturing the HTTP traffic

I captured on the `VMware Network Adapter VMnet1` adapter in Wireshark, with the display filter `tcp.port == 80`, and ran the curl command again. The capture shows the TCP three-way handshake (`SYN`, `SYN/ACK`, `ACK`), then the HTTP request and response, then the connection closing with `FIN`.

![TCP handshake and HTTP in Wireshark](screenshots/10-wireshark-http-handshake.png)

The request is plain text. Anyone on the network can read the host, the path and that the client is curl:

![The HTTP GET request](screenshots/11-wireshark-http-get-request.png)

So is the response, with the server software (nginx), the headers and the page itself:

![The HTTP response](screenshots/12-wireshark-http-response.png)

### 7. HTTPS with a self-signed certificate

I made a certificate and a private key with openssl. `-x509` makes a self-signed certificate directly, `-nodes` leaves the key without a password so nginx can start by itself, and the key is only readable by root.

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/web.key -out /etc/ssl/certs/web.crt \
  -subj "/CN=web.lab.local"
```

Then I added a second `server` block to `/etc/nginx/sites-available/default` that listens on port 443 with TLS, checked the syntax with `sudo nginx -t` and applied it with `sudo systemctl reload nginx`:

```
server {
    listen 443 ssl;
    server_name web.lab.local;

    ssl_certificate     /etc/ssl/certs/web.crt;
    ssl_certificate_key /etc/ssl/private/web.key;

    root /var/www/html;
    index index.nginx-debian.html;
}
```

From `client` I fetched the page over HTTPS. The `-k` flag tells curl to accept a certificate it cannot verify, because nobody trusted has signed mine:

```
curl -k https://192.168.50.10
```

In Wireshark (`tcp.port == 443`) the order is: TCP handshake, then the TLS handshake (`Client Hello` and `Server Hello`), then only `Application Data`. There is no readable `GET` anywhere.

![TCP and TLS handshake in Wireshark](screenshots/13-wireshark-https-handshake.png)

Inside one of the `Application Data` packets the content is only encrypted bytes. The same page that was readable in step 6 is now hidden:

![Encrypted application data](screenshots/14-wireshark-https-encrypted-data.png)

## What I learned

- A clone gets a new MAC address, so a network config that matches on MAC address stops working on the clone. Matching on the interface name works.
- `netplan try` applies a change with an automatic rollback, which is safer than `netplan apply` on a machine I can only reach through its own network.
- With DHCP turned off, every machine needs a fixed address, and the two servers and the client must be in the same subnet to reach each other.
- The IPv6 address of a network card is built from its MAC address, so I blurred it in the screenshots.
- HTTP is plain text: the request, the headers and the page can all be read from a capture. HTTPS keeps the IP addresses, ports, packet sizes and timing visible, but hides the URL, the headers and the content.
- A TLS connection starts with the normal TCP handshake, then the TLS handshake, and only then the HTTP traffic. With TLS 1.3 even the certificate exchange is encrypted.
- A self-signed certificate gives encryption but no proof of who the server is, which is why curl needs `-k`.
- `sudo nginx -t` checks a config before it is applied, so a typo does not take the site down.

The capture files themselves are not in the repo.
