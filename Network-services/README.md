# Network services lab

> Three Ubuntu Server VMs on an isolated network: a web server (HTTP and HTTPS), a DNS server and a time server, with the traffic captured and compared in Wireshark.

## At a glance

- **Goal:** Build a small client-server lab where a web server, a DNS server and a client talk to each other, and follow the traffic in Wireshark.
- **Result:** `web` serves a page over HTTP and HTTPS (self-signed certificate), `dns` is a DNS server (dnsmasq) and a time server (chrony), and `client` uses all of them. Each protocol is captured, so plain-text and encrypted traffic can be compared.
- **Skills:** Isolated lab networks in VMware, fixed IPs with netplan, Linux services, TLS certificates with openssl, DNS and NTP configuration, troubleshooting with `dig` and `chronyc`, packet analysis in Wireshark.
- **Tools:** VMware Workstation, Ubuntu Server 26.04, netplan, nginx, openssl, dnsmasq, chrony, `curl`, `dig`, `ss`, Wireshark.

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
| `dns` | DNS server (dnsmasq) and time server (chrony) | 192.168.50.11/24 |
| `client` | Tests everything | 192.168.50.20/24 |

## What the captures showed

| Service | Protocol and port | Visible on the network | In Wireshark |
|---|---|---|---|
| HTTP | TCP 80 | Everything, in plain text | TCP handshake, then `GET /` and `200 OK` ([request](screenshots/11-wireshark-http-get-request.png), [response](screenshots/12-wireshark-http-response.png)) |
| HTTPS | TCP 443, TLS 1.3 | Only addresses, ports, sizes and timing | TCP handshake, `Client Hello`, `Server Hello`, then only `Application Data` ([handshake](screenshots/13-wireshark-https-handshake.png), [encrypted data](screenshots/14-wireshark-https-encrypted-data.png)) |
| DNS | UDP 53 | Every name that is looked up | One query and one response ([capture](screenshots/20-wireshark-dns-query-response.png)) |
| NTP | UDP 123 | The time exchange | A client and a server packet, repeated every 64 seconds ([capture](screenshots/24-wireshark-ntp-packets.png)) |

## Steps

### 1. Build the lab

I used Ubuntu Server and not the desktop version: no graphical interface, less memory, closer to a real server and less background traffic in my captures. I made one base VM with the tools all machines need (`curl`, `dig`, `tcpdump`, `open-vm-tools`), cloned it three times and set the hostnames, for example `sudo hostnamectl set-hostname web` ([VM library](screenshots/01-vm-library.png)).

The VMs sit on VMware's host-only network `VMnet1` (`192.168.50.0/24`) with VMware's DHCP turned off, so the traffic is isolated and Wireshark can capture it on my computer without touching my real network.

![VMnet1 in the Virtual Network Editor](screenshots/02-virtual-network-editor.png)

Each VM gets a fixed address in its netplan file. The file picks the card by name (`ens33`), here for `web`:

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

I applied it with `sudo netplan try`, which rolls back after two minutes unless I confirm, so a typo cannot lock me out. I checked each machine with `ip -br a` ([web](screenshots/04-web-ip.png), [dns](screenshots/05-dns-ip.png), [client](screenshots/06-client-ip.png), [web's netplan file](screenshots/03-web-netplan-config.png)). Then `client` pinged both servers:

![Ping from client to web and dns](screenshots/07-ping-client-to-web-and-dns.png)

### 2. Web server over HTTP

nginx listens on port 80 on all addresses (`sudo ss -tlnp`, [screenshot](screenshots/08-ss-listening-ports.png)), and `curl http://192.168.50.10` from `client` returns the page ([screenshot](screenshots/09-curl-client-to-web.png)).

I captured on the `VMware Network Adapter VMnet1` adapter with the filter `tcp.port == 80`. The capture shows the TCP handshake (`SYN`, `SYN/ACK`, `ACK`), the request and response, and the closing `FIN` packets ([packet list](screenshots/10-wireshark-http-handshake.png)). The request is plain text, including the host, the path and the client (curl):

![The HTTP GET request](screenshots/11-wireshark-http-get-request.png)

### 3. Web server over HTTPS

I made a self-signed certificate with openssl. `-nodes` leaves the key without a password so nginx can start by itself, and the key file is only readable by root.

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/web.key -out /etc/ssl/certs/web.crt \
  -subj "/CN=web.lab.local"
```

I added a second `server` block to `/etc/nginx/sites-available/default`, checked it with `sudo nginx -t` and applied it with `sudo systemctl reload nginx`:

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

`curl -k https://192.168.50.10` fetches the page. `-k` is needed because nobody trusted has signed my certificate. In the capture (`tcp.port == 443`) the order is: TCP handshake, TLS handshake, then only `Application Data`. There is no readable `GET` anywhere ([handshake](screenshots/13-wireshark-https-handshake.png)). The same page that was readable over HTTP is now encrypted bytes:

![Encrypted application data](screenshots/14-wireshark-https-encrypted-data.png)

### 4. DNS with dnsmasq

`dns` answers for the lab domain. `systemd-resolved` already holds port 53 on `127.0.0.53` and `127.0.0.54`, so dnsmasq listens only on the lab address and both can run side by side. `/etc/dnsmasq.d/lab.conf`:

```
listen-address=192.168.50.11
bind-interfaces
no-resolv
local=/lab.local/
host-record=web.lab.local,192.168.50.10
host-record=dns.lab.local,192.168.50.11
host-record=client.lab.local,192.168.50.20
```

`no-resolv` is there because the lab has no internet and so no upstream servers. I checked the config with `sudo dnsmasq --test` and the ports with `sudo ss -tulnp | grep :53`:

![dnsmasq and systemd-resolved sharing port 53](screenshots/15-dns-listening-ports.png)

`dig @192.168.50.11 web.lab.local` from `client` returns `NOERROR` and the right address. The `aa` flag shows the answer came from the server's own records:

![dig web.lab.local](screenshots/16-dig-web-lab-local.png)

A name outside the lab (`google.com`) gets `REFUSED`, which is correct without an upstream ([screenshot](screenshots/17-dig-google-refused.png)).

To make `client` use the server by default, I added a `nameservers` section to its netplan file, at the same level as `addresses`:

```
      nameservers:
        addresses:
          - 192.168.50.11
        search:
          - lab.local
```

Now `dig web.lab.local` and `curl http://web.lab.local` work without extra options ([dig](screenshots/18-dig-default-resolver.png), [curl](screenshots/19-curl-by-name.png)). In `dig` the `SERVER` line shows `127.0.0.53`: the client's own `systemd-resolved` gets the question first and forwards it to `192.168.50.11`. In Wireshark (`udp.port == 53`) the lookup is one UDP query and one response, both in plain text. The client uses a random port and the server uses port 53:

![DNS query and response in Wireshark](screenshots/20-wireshark-dns-query-response.png)

### 5. Time with chrony

`dns` is also the time server. With no internet it serves its own clock, so the lab machines agree with each other. `/etc/chrony/conf.d/lab.conf` on `dns`:

```
allow 192.168.50.0/24
local stratum 10
```

`allow` lets the lab subnet ask for the time, and `local stratum 10` hands out the local clock when there is no upstream source. chrony listens on UDP port 123 ([screenshot](screenshots/21-ntp-server-on-dns.png)). On `client`, `/etc/chrony/conf.d/lab.conf` contains:

```
server 192.168.50.11 iburst prefer
```

At first the client reached the server but did not use it (see the first item under "Problems I ran into"). After the fix `chronyc sources` shows `^*`, the stratum is 11 (one more than the server) and the offset is a few microseconds:

![The client is synchronised](screenshots/23-chrony-synchronised.png)

In Wireshark (`udp.port == 123`) each time check is a client packet and a server packet of 90 bytes. After the quick burst at the start the client asks every 64 seconds, which matches the poll value 6 (2 to the power of 6). The server's reply shows its stratum, its reference ID (`127.127.1.1`, the local clock) and the timestamps ([reply](screenshots/25-wireshark-ntp-server-reply.png)):

![NTP packets in Wireshark](screenshots/24-wireshark-ntp-packets.png)

## Problems I ran into

- **Clones had no IPv4 address.** The installer's netplan file matches the network card by MAC address, and a clone gets a new MAC. Matching on the interface name (`ens33`) fixed it.
- **Port 53 was already in use.** `systemd-resolved` holds it on the loopback addresses, and dnsmasq wants all addresses. `listen-address` and `bind-interfaces` limit dnsmasq to the lab address.
- **chrony would not use the time server.** `chronyc sources` showed `^-` and `sudo chronyc selectdata -v` showed `W` (waits for others). `chronyc activity` showed 10 sources with unknown address ([screenshot](screenshots/22-chrony-unknown-sources.png)): Ubuntu's default config lists public NTP pools that cannot be reached without internet, and chrony kept waiting for them. I disabled the pool file by renaming it, which is easy to undo. This is only for an offline lab.

  ```
  sudo mv /etc/chrony/sources.d/ubuntu-ntp-pools.sources /etc/chrony/sources.d/ubuntu-ntp-pools.sources.disabled
  sudo systemctl restart chrony
  ```
- **Indentation in the netplan file.** My first `nameservers` section was indented one level too far, which would have made it part of the address entry. YAML uses indentation for structure, so it must line up with `addresses`.

## What I learned

- HTTP, DNS and NTP are readable by anyone on the network. HTTPS still shows addresses, ports, sizes and timing, but hides the URL, the headers and the content. With TLS 1.3 even the certificate exchange is encrypted.
- A TLS connection starts with the normal TCP handshake, then the TLS handshake, and only then the HTTP traffic.
- A self-signed certificate gives encryption but no proof of who the server is, which is why curl needs `-k`.
- Two services can use the same port if they listen on different addresses, like dnsmasq and `systemd-resolved` on port 53.
- A DNS lookup is a short UDP exchange. `NOERROR` means a good answer and `REFUSED` means the server will not resolve that name. A client normally asks its local resolver, which forwards the question.
- I used `.local` for the lab names, but it is reserved for multicast DNS and `dig` warns about it. For a real network `.home.arpa` or `.test` is better.
- NTP uses UDP port 123. Stratum is the distance from a real clock, and a client is one stratum higher than its server.
- The IPv6 address of a network card is built from its MAC address, so I blurred it, and the MAC addresses, in the screenshots.
- `sudo nginx -t`, `dnsmasq --test` and `netplan try` check a change before it takes effect.

The capture files themselves are not in the repo.
