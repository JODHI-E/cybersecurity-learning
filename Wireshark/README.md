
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
