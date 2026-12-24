# Network traffic analysis in my cybersecurity homelab

I built a two-machine lab in VirtualBox to practise reading packet captures. I started with a ping and a web request, then used Kali’s loopback interface to investigate DNS responses and compare HTTP with HTTPS.

| Investigation | What I found |
|---|---|
| [01 · ARP and ICMP](01-arp-icmp.md) | After I cleared a cached address, I saw a broadcast ARP request before the first ping. Later, the other machine sent a unicast ARP request. |
| [02 · TCP and HTTP](02-tcp-http.md) | I used TCP acknowledgements to account for 1,086 bytes of response data across two segments. |
| [03 · DNS and systemd](03-dns.md) | I used dnsmasq logs to distinguish a missing IPv6 record from a missing hostname, then tested the service after a reboot. |
| [04 · TLS and HTTPS](04-tls.md) | I could see the hostname and TCP handshake in Wireshark, but the HTTP request path was encrypted. |

## Lab setup

I connected both VMs to a VirtualBox internal network called `CyberLab` and assigned static addresses on `192.168.100.0/24`. I left the default gateway unset so the VMs could communicate locally. Metasploitable 2 is intentionally vulnerable, so I kept it isolated from my home network.

| Machine | Address | Role |
|---|---|---|
| Kali Linux | `192.168.100.10` | Wireshark capture point and HTTP client |
| Metasploitable 2 | `192.168.100.20` | Ping source and HTTP server |

I captured traffic on Kali’s `eth0` interface for Labs 01 and 02. In Labs 03 and 04 I ran both ends of the connection on Kali and captured on `lo`. The frame numbers in each write-up refer to that lab’s capture. I’ve included selected screenshots alongside the analysis.

<details>
<summary><strong><ins>Baseline VirtualBox Settings For Both Virtual Machines</ins></strong></summary>
  
| OS | Evidence |
|:---|:---:|
| Kali 2026.1 | <a href="Lab 01 - Clean Baseline kali.png"><img src="Lab 01 - Clean Baseline kali.png" width="500" alt="Kali Linux baseline configuration"></a> |
| Metasploitable 2 | <a href="Lab 01 - Clean Baseline msf.png"><img src="Lab 01 - Clean Baseline msf.png" width="500" alt="Metasploitable 2 baseline configuration"></a> |

</details>
