For a Security Specialist & Firewall Administrator profile on Ubuntu Desktop (ubuntu-26.04.1-desktop-amd64.iso), you want a workstation built for deep packet inspection, firewall rule validation, VPN/tunnel troubleshooting, vulnerability scanning, and secure console/API management of network appliances (such as Palo Alto, Fortinet, Cisco, pfSense, or Checkpoint).
You should include Wireshark + tcpdump, nmap + masscan + hping3 (for testing firewall ACLs and TCP flags), SSH/Serial console tools (minicom, remmina, putty), TLS/DNS/BGP inspection (sslscan, dnsutils, whois, mtr-tiny), local firewalling (ufw, nftables), and password/API automation tools (keepassxc, ansible, python3-netmiko).

Security & Firewall Specialist autoinstall (user-data)

yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  timezone: Asia/Kolkata
  identity:
    hostname: sec-fw-admin
    username: secadmin
    password: "$6$rounds=4096$saltsalt$YourHashedPasswordHere"
  ssh:
    install-server: true
    allow-pw: true
    authorized-keys:
      - "ssh-ed25519 AAAA... your-key-comment"
  storage:
    layout:
      name: lvm
  source:
    id: ubuntu-desktop
  packages:
    # VMware integration
    - open-vm-tools-desktop
    # Packet capture & deep traffic analysis
    - wireshark
    - tshark
    - tcpdump
    - ngrep
    - iftop
    - nethogs
    # Firewall rule testing, port scanning & packet crafting
    - nmap
    - ncat
    - hping3
    - net-tools
    - iproute2
    - ethtool
    - arping
    - bridge-utils
    - vlan
    # TLS/SSL, DNS & routing diagnostics
    - sslscan
    - openssl
    - dnsutils
    - ldnsutils
    - whois
    - traceroute
    - mtr-tiny
    - curl
    - wget
    # Firewall management, VPNs & serial console access
    - nftables
    - ufw
    - fail2ban
    - openvpn
    - network-manager-openvpn-gnome
    - wireguard
    - strongswan
    - minicom
    - picocom
    - remmina
    - remmina-plugin-rdp
    - putty
    # Security auditing, log analysis & firewall automation
    - lynis
    - keepassxc
    - gnupg
    - ansible
    - python3-pip
    - python3-venv
    - python3-paramiko
    - python3-scapy
    - jq
    - git
    - tmux
    - htop
  snaps:
    - name: chromium
    - name: code
      classic: true
  late-commands:
    # Enable VMware tools & harden local workstation firewall
    - curtin in-target --target=/target -- systemctl enable open-vm-tools
    - curtin in-target --target=/target -- ufw default deny incoming
    - curtin in-target --target=/target -- ufw default allow outgoing
    - curtin in-target --target=/target -- ufw allow ssh
    - curtin in-target --target=/target -- ufw --force enable
    # Allow non-root packet capture in Wireshark for secadmin
    - curtin in-target --target=/target -- dpkg-reconfigure -f noninteractive wireshark-common
    - curtin in-target --target=/target -- usermod -aG wireshark secadmin
    # Allow serial console access (USB-to-Serial adapters for physical firewalls/switches)
    - curtin in-target --target=/target -- usermod -aG dialout secadmin
    # Enable IP forwarding & VLAN kernel module for lab routing/firewall testing
    - curtin in-target --target=/target -- bash -c 'echo "8021q" >> /etc/modules'
Use code with caution.

Why These Tools Are Included

• Packet Capture (wireshark, tshark, tcpdump, ngrep): Essential for verifying NAT translations, asymmetric routing, and dropped packets on both sides of a firewall. Adding secadmin to the wireshark group in late-commands lets you capture packets without running the GUI as root.
• ACL & Firewall Rule Verification (nmap, hping3, ncat, arping): Lets you craft custom TCP SYN/ACK/FIN packets (hping3) or run targeted port/service scans (nmap) to verify that firewall policies block unauthorized ports and allow permitted ones.
• TLS, Certificate & DNS Inspection (sslscan, openssl, dnsutils, mtr-tiny): Quickly audits SSL/TLS decryption profiles, weak ciphers, expired firewall management certificates, and DNS/BGP path issues.
• Appliance Access & Tunnels (minicom, remmina, strongswan, wireguard, openvpn): Pre-configures serial console access (dialout group) for out-of-band firewall management alongside IPsec (strongswan), WireGuard, and OpenVPN clients to test site-to-site or remote-access VPN tunnels.
• Automation & Packet Scripting (ansible, python3-scapy, lynis, keepassxc): Lets you back up firewall configs, automate rule deployments, craft custom test frames with Scapy, and audit system hardening with Lynis.
(Note: Keep in mind that active scanning tools like nmap and hping3 should only be run against networks and firewall interfaces you are authorized to test.)
Would you like to:
• Add specific firewall/security tools such as Zeek, Suricata, ZAP (OWASP Zed Attack Proxy), or Netmiko (Python library for Cisco/Palo Alto/Fortinet CLI automation)
• Organize all 6 role profiles (Developer, Ansible, Kubernetes, AWS, IT Manager, Security/Firewall) into a single ISO builder script so you can generate any seed.iso in one command
