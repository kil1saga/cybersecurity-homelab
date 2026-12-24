[All labs](README.md) · [Next lab → TLS](04-tls.md)

# 03 · Why did two different DNS queries both return REFUSED?

I knew `server.test` existed because I’d created an IPv4 record for it. When I asked for its IPv6 address, I got the same response as I did for a name I’d made up. I wanted to see whether I could tell those two cases apart in the DNS logs.

## How I set up the test

Kali could ping Metasploitable at `192.168.100.20`, but a route lookup for the DNS server listed in `/etc/resolv.conf` returned “Network is unreachable”. I kept the lab isolated and ran dnsmasq on Kali’s loopback address. I used `dig @127.0.0.1` to direct each query to that server.

| Name | Record | Value |
|---|---|---|
| `server.test` | A | `192.168.100.20` |
| `www.test` | CNAME | `server.test` |

I set the TTL to 300 seconds. Both the client and DNS server ran on Kali, so I captured on `lo`. Metasploitable’s address was part of the answer. The DNS queries stayed on Kali.

## Comparing the answers

I repeated these lookups after adding `local=/test/` to the configuration. This told dnsmasq to answer for the entire `.test` domain locally. I also moved the configuration into a systemd service and enabled query logging.

```bash
dig @127.0.0.1 server.test A
dig @127.0.0.1 server.test AAAA
dig @127.0.0.1 nonexistent.test A
```

| Query | Original result | After the change | Answers |
|---|---|---|---:|
| `server.test A` | NOERROR | NOERROR | 1 |
| `server.test AAAA` | REFUSED | NOERROR (NODATA) | 0 |
| `nonexistent.test A` | REFUSED | NXDOMAIN | 0 |

The two empty answers now had different meanings. At 18:03:09, dnsmasq logged `NODATA-IPv6` for the existing hostname. Eight seconds later it logged `NXDOMAIN` for the missing name. The earlier refusals alone couldn’t establish whether either name existed.

<details>
<summary><strong><ins>Compare the live journal with the two dig responses</ins></strong></summary>

![Kali terminal with NODATA-IPv6 and NXDOMAIN in the journal beside the corresponding dig results](03-dns-journal.webp)

</details>

## Does loopback skip the TCP handshake?

I initially thought the handshake was missing because both endpoints had the same IP address. I kept the name, record type and address the same and changed the transport.

```bash
dig @127.0.0.1 server.test A
dig @127.0.0.1 server.test A +tcp
```

The first query used UDP. With TCP, frames 1–3 showed SYN, SYN-ACK and ACK. The ports distinguished the client (`49628`) from the server (`53`). Frames 4 and 6 carried the DNS query and response, both with transaction ID `0x6408`. Ten frames covered the full TCP exchange.

<details>
<summary><strong><ins>View the DNS exchange over TCP</ins></strong></summary>

![Wireshark showing the handshake on loopback and matching DNS transaction IDs in frames 4 and 6](03-dns-tcp.webp)

</details>

## Verifying the service after reboot

Running dnsmasq in a terminal meant I had to recreate the setup each time I restarted Kali. I saved the settings in `/etc/cyberlab-dns.conf` and created `cyberlab-dns.service` with a syntax check before startup. After rebooting I ran these checks before starting anything manually.

```bash
systemctl is-enabled cyberlab-dns
systemctl is-active cyberlab-dns
dig @127.0.0.1 www.test A
```

The service was enabled and active. The lookup returned two answers. I’d initially put that down to caching, but the answer types explained it. The CNAME pointed to `server.test` and the A record supplied the IPv4 address.

<details>
<summary><strong><ins>View the startup log and the alias lookup</ins></strong></summary>

![Service status and DNS answer showing www.test as an alias for server.test and the address 192.168.100.20](03-dns-reboot.webp)

</details>

## What I’d check in an investigation

I’d separate refusals, missing names and missing record types before counting failed lookups. To establish whether a host connected to an address it received, I’d look for a subsequent connection in network or endpoint logs.

[Next lab → What could I still see over HTTPS?](04-tls.md)
