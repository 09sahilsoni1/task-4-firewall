# Firewall Commands (Windows - PowerShell)

# List all rules
netsh advfirewall firewall show rule name=all

# Block Telnet (port 23)
New-NetFirewallRule -DisplayName "Block Telnet" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block

# Remove Telnet block
Remove-NetFirewallRule -DisplayName "Block Telnet"
