Welcome to the Ansible wiki!
For an [Ansible](https://docs.ansible.com/projects/ansible/latest/index.html) profile, it helps to separate the Control Node (where you write and run playbooks) from a Managed Node (target servers/VMs you configure). Below is a complete autoinstall YAML tailored for an Ansible Control Node on Ubuntu Desktop (ubuntu-26.04.1-desktop-amd64.iso), including linting, testing tools (Molecule), SSH helpers, and a passwordless ansible automation user.

Ansible Control Node autoinstall (user-data)

yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  timezone: Asia/Kolkata
  identity:
    hostname: ansible-control
    username: ansible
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
    # VMware integration & networking
    - open-vm-tools-desktop
    - net-tools
    - curl
    - wget
    - dnsutils
    - iputils-ping
    # Ansible & Python automation ecosystem
    - ansible
    - ansible-lint
    - python3-pip
    - python3-venv
    - python3-paramiko
    - python3-jmespath
    - python3-netaddr
    - python3-winrm
    # SSH, secrets & CLI tools
    - sshpass
    - git
    - gh
    - yamllint
    - jq
    - tree
    - tmux
    - vim
    # Containers (for Molecule testing & Execution Environments)
    - docker.io
    - docker-compose-v2
  snaps:
    - name: code
      classic: true
  late-commands:
    # Enable VMware tools & Docker
    - curtin in-target --target=/target -- systemctl enable open-vm-tools
    - curtin in-target --target=/target -- systemctl enable docker
    - curtin in-target --target=/target -- usermod -aG docker ansible
    # Grant passwordless sudo to the ansible user
    - curtin in-target --target=/target -- bash -c 'echo "ansible ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ansible && chmod 0440 /etc/sudoers.d/ansible'
    # Pre-create standard Ansible directory layout and clean ansible.cfg
    - curtin in-target --target=/target -- mkdir -p /home/ansible/ansible/{inventories,playbooks,roles,group_vars,host_vars}
    - |
      curtin in-target --target=/target -- bash -c 'cat <<EOF > /home/ansible/ansible/ansible.cfg
      [defaults]
      inventory = ./inventories/hosts.ini
      roles_path = ./roles
      host_key_checking = False
      retry_files_enabled = False
      interpreter_python = auto_silent
      EOF'
    - curtin in-target --target=/target -- chown -R 1000:1000 /home/ansible/ansible
    # Generate an ED25519 SSH keypair automatically for connecting to managed nodes
    - curtin in-target --target=/target -- sudo -u ansible ssh-keygen -t ed25519 -N "" -f /home/ansible/.ssh/id_ed25519
Use code with caution.

Why These Packages Are Included

• ansible & ansible-lint: Installs Ansible Core, community collections, and the official linter to catch syntax or best-practice errors before running playbooks.
• Python Helpers (python3-jmespath, python3-netaddr, python3-winrm): Enables advanced Jinja2 filters (json_query, ipaddr) and lets you manage Windows hosts over WinRM out of the box.
• sshpass & yamllint: Allows password-based SSH bootstrap (--ask-pass) on brand-new VMs before keys are copied, plus strict YAML formatting checks.
• docker.io: Lets you test roles locally in isolated containers using Ansible Molecule or run Ansible Execution Environments (ansible-navigator).
• Automated late-commands Setup: Pre-generates an ed25519 SSH keypair at ~/.ssh/id_ed25519, configures passwordless sudo, and scaffolds a ready-to-use ~/ansible/ project folder with host-key checking disabled for lab VMs.
(Note: If you are building an Ansible Managed Node instead—the target VMs that Ansible configures—you only need openssh-server, python3, open-vm-tools, your control node's public SSH key in authorized-keys, and passwordless sudo.)
Would you like me to:
Add Ansible Molecule and ansible-navigator installation to the late-commandsGenerate a matching lightweight Managed Node user-data template so you can spin up target VMs to test your playbooks against