[All labs](../README.md)

# 01 · What happens before the first ping?

I wanted to see how Metasploitable could send traffic to Kali when it knew Kali’s IP address but had no usable MAC address cached.

## Test

I started a capture on Kali’s `eth0` and applied the Wireshark display filter `arp or icmp`. On Metasploitable I checked the ARP cache, removed the entry for Kali and sent four pings.

```bash
arp -a
sudo arp -d 192.168.100.10
arp -a
ping -c 4 192.168.100.10
```

The entry showed `<incomplete>` after deletion. All four pings received replies. The first took 4.56 ms and the next three took less than 1 ms each.

![Metasploitable terminal showing the ARP entry before and after deletion and four successful pings](../evidence/ping.png)

## What the capture showed

| Frames | Observation |
|---|---|
| 13–14 | Metasploitable broadcast a request for the owner of 192.168.100.10. Kali replied with its MAC address. |
| 15–22 | Four ICMP Echo Requests each received a matching Echo Reply. |
| 23–24 | Kali sent an ARP request directly to Metasploitable, which replied. |

![Wireshark showing the initial broadcast, four ICMP exchanges and the later unicast ARP exchange](../evidence/arp-icmp.webp)

## What changed my understanding

I initially thought of ARP requests as broadcasts. Comparing the Destination column in frames 13 and 23 showed me that a host can also send a request directly to a known MAC address. The later exchange is consistent with a neighbour reachability check.

The first ping was slower, but timing alone couldn’t tell me why. The capture confirmed that ARP resolution happened before the first Echo Request. It didn’t establish how much of the delay came from ARP.

[Next lab · TCP and HTTP](02-tcp-http.md)
