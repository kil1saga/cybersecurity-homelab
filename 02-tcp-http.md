[All labs](../README.md)

# 02 · How much data did the web server send?

A 144-byte frame carried my HTTP request. I wanted to work out how many of those bytes belonged to HTTP and apply the same reasoning to the reply.

## Test

I captured traffic on Kali’s `eth0`, filtered it with `tcp.port == 80` and requested the root page of my lab server.

```bash
curl -i http://192.168.100.20/
```

I initially expected both ends to use port 80. Frame 1 showed that Kali chose temporary port **55986**. The server replied from port **80** to that same client port.

![Wireshark showing the TCP handshake, GET request, HTTP response and connection closure](../evidence/tcp-http.webp)

## Following the connection

| Frames | Observation |
|---|---|
| 1–3 | Kali sent SYN, the server returned SYN-ACK and Kali completed the handshake with ACK. |
| 4–5 | Kali sent `GET / HTTP/1.1`. The server acknowledged the next expected byte with ACK 79. |
| 6–9 | The server sent two data segments. Wireshark displayed the reassembled `HTTP/1.1 200 OK` response at frame 8. |
| 10–12 | Kali initiated closure with FIN-ACK. The server returned FIN-ACK and Kali sent the final ACK. |

## Checking the byte counts

I used Wireshark’s relative sequence numbers. Within each direction, I subtracted the starting sequence number from the next acknowledgement sent by the receiver.

| Data frame | Starting sequence | Next ACK | TCP payload |
|---|---:|---:|---:|
| 4 · Request | 1 | 79 | 78 bytes |
| 6 · Response | 1 | 1,082 | 1,081 bytes |
| 8 · Response | 1,082 | 1,087 | 5 bytes |

The request frame contained **66 bytes of overhead** (144 − 78). Frame 6 gave the same result (1,147 − 1,081). The server sent **1,086 bytes** of TCP payload in total, including HTTP headers and chunked transfer framing. The HTML body alone was smaller.

Kali’s sequence number stayed at 79 while it acknowledged the response. Those acknowledgements carried no data. Its FIN then consumed one sequence number, which explains the 80 in the final ACK.

## Security takeaway

I could read the request path, user agent and response headers in the HTTP stream. The server also advertised its software versions. Those headers are clues about the system, but they don’t establish its patch status. With HTTPS over TCP, a passive observer without decryption keys could still see the endpoints, handshake, timing and packet sizes.

[Previous lab · ARP and ICMP](01-arp-icmp.md)
