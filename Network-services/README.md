# Network services lab

> Work in progress. Sections are added as I build each part.

## At a glance

- **Goal:** Build a small client-server lab where a web server, a DNS server and a client talk to each other, and follow the traffic in Wireshark. The parts are a web server over HTTP and HTTPS, DNS and NTP.
- **Result so far:** A web server (nginx) runs on an Ubuntu VM. With `ss` I checked which ports it listens on, and with `curl` I fetched its page.
- **Skills:** Linux services, listening ports and sockets (`ss`), HTTP requests with `curl`, building an isolated lab network.
- **Tools:** VMware Workstation, Ubuntu 26.04, nginx, `ss`, `curl`.

## Setup

The lab uses VMs cloned from my base VM, named after their role: `web`, `client` and `dns`. The base VM is never changed, only its clones.

The lab network is the VMware host-only network `VMnet1`, with the subnet `192.168.50.0/24`. I turned off VMware's DHCP service, so every machine gets a fixed address that I set myself. The network is isolated, so Wireshark can capture on its own adapter and my real network never ends up in the captures.

## 1. Web server

I wanted a web server to test against, so I installed nginx on `web` while the VM still had internet access.

```
sudo apt update
sudo apt install -y nginx curl dnsutils tcpdump
```

`ss` shows which sockets are listening. The flags mean TCP (`t`), listening (`l`), numbers instead of names (`n`) and the process behind each socket (`p`).

```
sudo ss -tlnp
```

nginx listens on port 80 on `0.0.0.0` (and `[::]` for IPv6), which means any machine that can reach the server can connect to it. The printing service on port 631 listens on `127.0.0.1`, which means only the VM itself can reach it. The DNS resolver that comes with Ubuntu holds port 53 locally.

![Listening ports on the web server, with nginx on port 80](screenshots/01-ss-listening-ports.png)

`curl` fetched the page from the server and returned nginx's welcome page.

```
curl http://localhost
```

## What I learned

- `0.0.0.0` means a service listens on all addresses, while `127.0.0.1` means it can only be reached from the machine itself. That is why a service can run but still be unreachable from another VM.
- `ss` needs `sudo` to show the process name behind a port.
- Ubuntu's built-in DNS resolver already uses port 53, which I have to deal with before I set up my own DNS server.

The capture files themselves are not in the repo.
