# Firewall Basics (iptables)

```bash
# Allow SSH (port 22)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Deny HTTP (port 80)
sudo iptables -A INPUT -p tcp --dport 80 -j DROP

# View active rules
sudo iptables -L -v
```

After applying the DROP rule, a port scan against port 80 from another machine
on the lab network showed the port as filtered/closed — demonstrating a basic
blocked port-scan attempt.
