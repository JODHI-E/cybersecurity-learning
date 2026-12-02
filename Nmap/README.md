
## Practical Lab 1: Localhost Scan

### Environment
- OS: Kali Linux
- Nmap: 7.99
- Target: 127.0.0.1

### Commands
- nmap --version
- nmap 127.0.0.1
- nmap -sV 127.0.0.1

### Findings
- Host was up.
- 1000 TCP ports were scanned.
- All 1000 scanned ports were closed.
- No open ports were identified.
- No service versions were identified.

### Conclusion
Successfully performed a localhost scan
and learned basic port scanning and
service detection using Nmap.


---

# Practical Lab 2: Open Port Detection

## Command

```bash
nmap -sV -p 8000 127.0.0.1
```

## Findings

- Port: 8000/tcp
- State: Open
- Service: HTTP
- Version: SimpleHTTPServer 0.6
- Technology: Python 3.14.6

## Conclusion

Successfully identified an open HTTP port on localhost
and used Nmap service-version detection to identify
the service running on port 8000.


## Practical Lab Screenshots

### 1. Nmap Version
Command: `nmap --version`

![Nmap Version](screenshots/Nmap%20Version.png)

### 2. Localhost Scan
Command: `nmap 127.0.0.1`

![Localhost Scan](screenshots/localhost-scan.png)

### 3. Open Port Detection
Command: `nmap -sV -p 8000 127.0.0.1`

![Open Port Detection](screenshots/open-port-detection.png)

