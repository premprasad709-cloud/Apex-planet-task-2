# Wireshark Packet Analysis

- Captured HTTP, FTP, and DNS traffic between Kali and Metasploitable2.
- Applied filter `ftp` and located credentials sent in cleartext over an
  unencrypted FTP session — demonstrates the risk of plaintext protocols.
- Simulated a SYN flood attack with hping3 and observed the traffic pattern:

```bash
hping3 -S --flood -p 80 <target-ip>
```

See `screenshots/` for the capture showing FTP credentials and the SYN flood pattern.
