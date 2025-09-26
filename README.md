# Task 4: Setup and Use a Firewall on Windows/Linux

## Objective
Configure and test basic firewall rules to allow or block traffic.

## Steps Performed

### Linux (UFW)
1. Check firewall status:
   ```bash
   sudo ufw status verbose
   ```
2. Block Telnet (port 23):
   ```bash
   sudo ufw deny 23/tcp
   ```
3. Allow SSH (port 22):
   ```bash
   sudo ufw allow 22/tcp
   ```
4. Remove Telnet block:
   ```bash
   sudo ufw delete deny 23/tcp
   ```

### Windows (PowerShell)
1. List all rules:
   ```powershell
   netsh advfirewall firewall show rule name=all
   ```
2. Block Telnet (port 23):
   ```powershell
   New-NetFirewallRule -DisplayName "Block Telnet" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block
   ```
3. Remove Telnet block:
   ```powershell
   Remove-NetFirewallRule -DisplayName "Block Telnet"
   ```

### Testing
- Linux: `telnet localhost 23` → should fail.
- Windows: `Test-NetConnection -Port 23 localhost` → should be blocked.

---

## Interview Questions & Answers

1. **What is a firewall?**
   A security device/software that filters network traffic.

2. **Difference between stateful and stateless firewall?**
   - Stateful: Tracks active connections.
   - Stateless: Filters packets individually.

3. **Inbound vs Outbound rules?**
   - Inbound: Controls incoming traffic.
   - Outbound: Controls outgoing traffic.

4. **How does UFW simplify firewall management?**
   Provides simple commands instead of complex iptables rules.

5. **Why block port 23 (Telnet)?**
   Telnet is insecure and transmits data in plaintext. Use SSH instead.

6. **Common firewall mistakes?**
   Misconfigured rules, leaving ports open, not monitoring logs.

7. **How does a firewall improve network security?**
   Prevents unauthorized access and filters malicious traffic.

8. **What is NAT in firewalls?**
   Network Address Translation – hides internal IPs behind a public IP.

---

## Repository Structure

```
task-4-firewall/
│── README.md
│── firewall_commands_linux.md
│── firewall_commands_windows.md
│── screenshots/       # Add screenshots here
│── report/            # Task PDF + notes
```

---

## Deliverables
- Firewall configuration steps (Linux + Windows)
- Screenshots of applied rules (to be added in `/screenshots`)
- This README with interview answers
- Original task PDF in `/report`
