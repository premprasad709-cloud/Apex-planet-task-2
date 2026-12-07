# Nmap Scan Report — Target: Metasploitable2

## Commands used
```bash
# TCP SYN scan
nmap -sS <target-ip>

# UDP scan
nmap -sU <target-ip>

# Service version detection
nmap -sV <target-ip>

# OS detection
nmap -O <target-ip>
```

## Findings
| Port | Service | Version | Notes |
|---|---|---|---|
| 21 | FTP | vsftpd 2.3.4 | Known backdoor vulnerability (CVE-2011-2523) |
| 22 | SSH | OpenSSH | — |
| 80 | HTTP | Apache | Hosts DVWA / test apps |
| 445 | SMB | Samba | Check for known SMB exploits |

*(Replace with your actual scan output — see screenshots/ for raw terminal captures.)*
