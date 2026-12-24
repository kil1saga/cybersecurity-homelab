[All labs](README.md) · [Previous lab → DNS](03-dns.md)

# 04 · What could I still see over HTTPS?

In [Lab 02](02-tcp-http.md), I could read the HTTP request and response in Wireshark. I thought switching to HTTPS would hide the TCP handshake too. The first three frames of this capture showed exactly where I’d gone wrong.

## Test setup

I created a one-day self-signed certificate for `localhost` with a 2048-bit RSA key. I ran the OpenSSL test server and curl on Kali, captured on `lo` and applied the display filter `tcp.port == 8443`.

With the certificate and private key already on Kali, I started the server in one terminal.

```bash
openssl s_server -accept 127.0.0.1:8443 -cert lab.crt -key lab.key -www -tls1_3
```

In a second terminal I told curl to trust the lab certificate for this request.

```bash
curl -4 --cacert lab.crt -i https://localhost:8443/lab9
```

I chose `/lab9` as a string I could look for in the TCP stream. The server was restricted to TLS 1.3, so this test didn’t measure which other versions the client and server could negotiate.

## Reading the capture

| Frames | What I saw |
|---|---|
| 1–3 | The client opened a TCP connection from port 59150 to 8443. Both addresses were 127.0.0.1. |
| 4 | Client Hello included the server name `localhost` and offered `h2` and `http/1.1`. |
| 6 | Server Hello selected TLS 1.3 and `TLS_AES_256_GCM_SHA384`. Encrypted records followed in the same frame. |
| 8–15 | Wireshark showed additional encrypted records and a TCP acknowledgement. The record labels alone couldn’t identify which one carried my GET request. |
| 16–18 | The server sent the first FIN, the client responded with FIN-ACK and the server acknowledged it. |

<details>
<summary><strong><ins>View all 18 frames</ins></strong></summary>

![Wireshark showing TCP setup, TLS records and connection closure on loopback](04-tls-connection.webp)

</details>

## Why did Wireshark show TLS 1.2 as well?

The Server Hello had two version fields. I checked the selected version against [RFC 8446, section 4.2.1](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.1).

| Server Hello field | Value | Interpretation |
|---|---|---|
| Legacy version | `0x0303` | TLS 1.2 value retained for compatibility |
| Supported Versions extension | `0x0304` | Server selected TLS 1.3 |

The same frame showed `X25519MLKEM768` in the key share. I recorded that separately from the RSA key in my certificate and the cipher suite selected for the connection.

<details>
<summary><strong><ins>Inspect the two Hello messages</ins></strong></summary>

**Frame 4 · Client Hello**  
The server name is visible under the server_name extension.

![Client Hello with localhost in the server name extension](04-client-hello.webp)

**Frame 6 · Server Hello**  
The selected version appears beneath supported_versions.

![Server Hello showing the legacy version, TLS 1.3 selection, cipher suite and key share](04-server-hello.webp)

</details>

## Following the TCP stream

I could pick out `localhost`, `h2` and `http/1.1` in the ASCII view. Those strings came from the client’s handshake. They showed which application protocols the client offered. I couldn’t use them to identify the HTTP version the server chose.

| Evidence | Lab 02 · HTTP | Lab 04 · HTTPS |
|---|---|---|
| TCP ports and handshake | Visible | Visible |
| Request line | `GET / HTTP/1.1` | I knew I’d requested `/lab9` from curl. I couldn’t read it in the stream. |
| Response status and HTML | Readable | Encrypted |

<details>
<summary><strong><ins>View the TCP stream in ASCII</ins></strong></summary>

![TCP stream showing localhost and the offered protocols among binary handshake data](04-tcp-stream.webp)

</details>

## What I’d report

The capture establishes that a client requested the hostname `localhost` in the handshake and negotiated TLS 1.3. To confirm the exact HTTP path or response status independently, I’d check the client output or server access logs. The distinction matters when reporting what a network sensor actually observed.
