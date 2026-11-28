
## Lab 1: DNS Traffic Analysis

### Objective
Capture and analyse DNS traffic using Wireshark.

### Tools
- Kali Linux
- Wireshark 4.6.6
- nslookup

### Display Filter
`dns`

### Observations
- Captured 182 total packets.
- 10 packets matched the DNS filter.
- Source IP: 192.168.122.128
- DNS Server: 192.168.122.2
- Protocol: UDP
- Destination Port: 53
- Queried domain: example.com
- Query types: A, AAAA and PTR.

### DNS Response
IPv4 addresses observed:
- 104.20.23.154
- 172.66.147.243

### Conclusion
Successfully captured DNS queries and responses
and identified DNS server communication,
IPv4 records, IPv6 records and reverse lookups.

### Screenshot
![DNS Analysis](screenshots/dns-analysis.png)


## Lab 2: ICMP Traffic Analysis

### Objective
Understand ICMP communication using Wireshark.

### Command
`ping -c 4 example.com`

### Display Filter
`icmp`

### Observations
- Identified ICMP Echo Request packets.
- Identified ICMP Echo Reply packets.
- Observed communication between source and destination.
- Studied ICMP packet flow.

### Conclusion
Successfully captured and analysed ICMP
Echo Request and Echo Reply packets.

### Screenshot
![ICMP Analysis](screenshots/icmp-analysis.png)


# Wireshark - TCP Analysis

## Lab 3: TCP Three-Way Handshake

### Objective
Understand how TCP establishes a connection.

### Command
curl http://example.com

### Wireshark Display Filter
tcp.port == 80

### Observations

**1. SYN**
Client requests a TCP connection.

**2. SYN-ACK**
Server acknowledges the request.

**3. ACK**
Client confirms the connection.

### HTTP Communication
- HTTP GET request observed.
- HTTP 200 OK response observed.
- TCP connection termination observed.

### Conclusion
Successfully captured and analysed TCP
connection establishment and HTTP communication
using Wireshark.

### Screenshot
![TCP Handshake](screenshots/tcp-three-way-handshake.png)


# Wireshark - HTTP vs HTTPS Traffic Analysis

## Objective
Understand the differences between HTTP and HTTPS communication by capturing and analysing network traffic using Wireshark.

## Tools Used
- Kali Linux
- Wireshark 4.6.6
- cURL

---

## Lab 1: HTTP Traffic Analysis

### Command
```bash
curl http://example.com
```

### Wireshark Display Filter
```text
http
```

### Observations
- Captured HTTP communication.
- Identified HTTP GET request.
- Observed HTTP response.
- Identified HTTP status code.
- Observed readable HTTP headers and content.

### Default Port
80

### Screenshot
![HTTP Analysis](screenshots/http-analysis.png)

---

## Lab 2: HTTPS Traffic Analysis

### Command
```bash
curl https://example.com
```

### Wireshark Display Filter
```text
tls
```

### Observations
- Captured TLS communication.
- Observed TLS Client Hello.
- Observed TLS Server Hello.
- Identified encrypted application data.
- Understood the role of encryption in HTTPS.

### Default Port
443

### Screenshot
![HTTPS Analysis](screenshots/https-analysis.png)

---

## HTTP vs HTTPS Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Encryption | No | Yes |
| Security | Less secure | More secure |
| Protocol | HTTP | HTTP over TLS |
| Data visibility | Readable application data | Encrypted application data |

## Key Learnings
- Difference between HTTP and HTTPS.
- HTTP GET requests and responses.
- TLS handshake basics.
- Importance of encrypted communication.
- Wireshark display filters.

## Conclusion
Successfully captured and analysed HTTP and HTTPS traffic using Wireshark and understood the importance of encryption in secure communication.

All experiments were performed in my own authorised lab environment.
