# Network traffic analysis in my cybersecurity homelab

I built a two-machine lab in VirtualBox to practise reading packet captures. I started with a ping, then followed a web request from the first TCP handshake packet to the final acknowledgement.

| Investigation | What I found |
|---|---|
| [01 · ARP and ICMP](labs/01-arp-icmp.md) | After I cleared a cached address, I saw a broadcast ARP request before the first ping. Later, the other machine sent a unicast ARP request. |
| [02 · TCP and HTTP](labs/02-tcp-http.md) | I used TCP acknowledgements to account for 1,086 bytes of response data across two segments. |

## Lab setup

I connected both VMs to a VirtualBox internal network called `CyberLab` and assigned static addresses on `192.168.100.0/24`. I left the default gateway unset so the VMs could communicate locally. Metasploitable 2 is intentionally vulnerable, so I kept it isolated from my home network.

| Machine | Address | Role |
|---|---|---|
| Kali Linux | `192.168.100.10` | Wireshark capture point and HTTP client |
| Metasploitable 2 | `192.168.100.20` | Ping source and HTTP server |

I captured traffic on Kali’s `eth0` interface. The frame numbers in each write-up refer to that lab’s capture. I’ve included selected screenshots alongside the analysis.
