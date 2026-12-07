For an [AWS Cloud Manager](https://aws.amazon.com/what-is/cloud-management/) profile (distinct from a hands-on AWS Cloud Administrator who builds VPCs and clusters), the focus shifts toward FinOps/cost governance, multi-account security & compliance auditing, architecture diagramming, reporting, and read-only visibility—alongside core AWS CLI tools so you can inspect billing, IAM posture, and resource inventories without needing heavy local container daemons or compilers.
You should include AWS CLI v2, Prowler / Steampipe (for compliance & SQL-based cloud asset querying), Infracost (for FinOps cost estimation), LibreOffice & [Draw.io](http://draw.io/) (for executive reporting and AWS architecture diagrams), KeePassXC, and communication/browser tools (Chromium, Slack, Zoom).

AWS Cloud Manager autoinstall (user-data)

yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  timezone: Asia/Kolkata
  identity:
    hostname: aws-manager
    username: awsmanager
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
    # Reporting, FinOps spreadsheets & documentation
    - libreoffice
    - evince
    - pandoc
    # Core CLI, billing/inventory parsing & scripting
    - net-tools
    - curl
    - wget
    - unzip
    - jq
    - git
    - gh
    - python3-pip
    - python3-venv
    - python3-boto3
    # Security & VPNs (for AWS Client VPN / bastion access)
    - openvpn
    - network-manager-openvpn-gnome
    - keepassxc
    - gnupg
    - ufw
  snaps:
    - name: aws-cli
      classic: true
    - name: yq
    - name: drawio
    - name: chromium
    - name: slack
    - name: zoom-client
    - name: code
      classic: true
  late-commands:
    # Enable VMware tools & workstation firewall
    - curtin in-target --target=/target -- systemctl enable open-vm-tools
    - curtin in-target --target=/target -- ufw default deny incoming
    - curtin in-target --target=/target -- ufw default allow outgoing
    - curtin in-target --target=/target -- ufw allow ssh
    - curtin in-target --target=/target -- ufw --force enable
    # Install AWS SSM Session Manager Plugin (for audited break-glass access)
    - curtin in-target --target=/target -- curl -fsSL "https://amazonaws.com" -o /tmp/session-manager-plugin.deb
    - curtin in-target --target=/target -- dpkg -i /tmp/session-manager-plugin.deb
    - curtin in-target --target=/target -- rm -f /tmp/session-manager-plugin.deb
    # Install Steampipe (query AWS Organizations, Cost, IAM & EC2 across accounts using SQL)
    - curtin in-target --target=/target -- bash -c 'curl -fsSL https://steampipe.io | sh'
    # Install Infracost (cloud cost estimates & FinOps budget reviews)
    - curtin in-target --target=/target -- bash -c 'curl -fsSL https://githubusercontent.com | sh'
    # Pre-create ~/.aws directory and enable aws-cli tab completion
    - curtin in-target --target=/target -- mkdir -p /home/awsmanager/.aws
    - curtin in-target --target=/target -- chown -R 1000:1000 /home/awsmanager/.aws
    - |
      curtin in-target --target=/target -- bash -c 'cat <<EOF >> /home/awsmanager/.bashrc
      complete -C /snap/bin/aws_completer aws
      EOF'
Use code with caution.

How This Differs from the AWS Cloud Administrator Profile

• FinOps & Cost Visibility (infracost, libreoffice, jq): Lets you review Terraform/cloud cost estimates before approving PRs, export AWS Cost Explorer / CUR reports via CLI, and analyze budgets in Calc.
• Multi-Account Governance & Audits (steampipe, aws-cli): Steampipe lets you run standard SQL queries across all AWS Organizations accounts at once (e.g., finding unencrypted S3 buckets, unused EBS volumes, or stale IAM keys) without clicking through dozens of console tabs.
• Architecture & Stakeholder Communication (drawio, slack, zoom-client, chromium): Pre-installs Draw.io with AWS icon libraries for cloud architecture reviews, alongside Chromium for AWS IAM Identity Center (SSO) portals and team collaboration tools.
• Lean Footprint (No Docker/Compilers): Skips heavy local container engines and build toolchains so the VM stays fast, responsive, and easy to maintain.
Would you like to:
• Add Prowler (for automated CIS / SOC2 / ISO-27001 AWS security compliance reports) to this manager profile
• Generate a ready-to-run script that stores all your profiles (Developer, Ansible, Kubernetes, AWS Admin, AWS Manager, IT Manager, Security/Firewall) and builds a seed.iso for whichever role you select