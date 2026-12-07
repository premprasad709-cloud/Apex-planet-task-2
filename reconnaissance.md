# Reconnaissance

## Passive Recon (no direct contact with target)
- **Whois** — looked up domain registration details.
- **Nslookup** — resolved domain names to IP addresses.
- **Google Dorking** — used operators like `site:`, `filetype:`, `intitle:` to find exposed info.
- **Shodan** — searched for internet-connected devices/services.

## Active Recon (direct interaction with target)
- Ping sweep across the lab subnet to discover live hosts.
- Banner grabbing on open ports to identify running services/versions.

```bash
# Ping sweep example (lab subnet)
for i in {1..254}; do ping -c 1 -W 1 192.168.56.$i | grep "64 bytes" & done

# Banner grabbing with netcat
nc -nv <target-ip> 21
```
