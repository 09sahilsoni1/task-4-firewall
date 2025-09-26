# Firewall Commands (Linux - UFW)

# Check status
sudo ufw status verbose

# Block Telnet (port 23)
sudo ufw deny 23/tcp

# Allow SSH (port 22)
sudo ufw allow 22/tcp

# Remove Telnet block
sudo ufw delete deny 23/tcp
