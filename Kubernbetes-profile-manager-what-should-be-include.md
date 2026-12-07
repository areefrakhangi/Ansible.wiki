For a Kubernetes Management / Workstation profile on Ubuntu Desktop (ubuntu-26.04.1-desktop-amd64.iso), your VM acts as the control workstation where you connect to remote clusters (EKS, AKS, GKE, or on-prem) and run lightweight local test clusters.
You should include kubectl, helm, k9s, kubectx/kubens, local cluster tools (kind or minikube), Docker, and YAML/JSON inspectors (yq, jq), plus shell autocompletion and aliases so you aren't typing full commands all day.

Kubernetes Manager autoinstall (user-data)

yaml
#cloud-config
autoinstall:
  version: 1
  locale: en_US.UTF-8
  keyboard:
    layout: us
  timezone: Asia/Kolkata
  identity:
    hostname: k8s-manager
    username: k8sadmin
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
    # VMware integration & networking diagnostics
    - open-vm-tools-desktop
    - net-tools
    - curl
    - wget
    - dnsutils
    - iputils-ping
    - tcpdump
    - socat
    - conntrack
    # Core CLI & YAML/JSON processing
    - git
    - jq
    - tmux
    - htop
    - bash-completion
    # Container runtime (needed for kind/minikube & building images)
    - docker.io
    - docker-compose-v2
  snaps:
    - name: kubectl
      classic: true
    - name: helm
      classic: true
    - name: k9s
    - name: yq
    - name: code
      classic: true
  late-commands:
    # Enable VMware tools & Docker
    - curtin in-target --target=/target -- systemctl enable open-vm-tools
    - curtin in-target --target=/target -- systemctl enable docker
    - curtin in-target --target=/target -- usermod -aG docker k8sadmin
    # Install kind (Kubernetes in Docker) for instant local multi-node test clusters
    - curtin in-target --target=/target -- curl -Lo /usr/local/bin/kind https://k8s.io
    - curtin in-target --target=/target -- chmod +x /usr/local/bin/kind
    # Install kubectx & kubens for fast cluster and namespace switching
    - curtin in-target --target=/target -- git clone https://github.com /opt/kubectx
    - curtin in-target --target=/target -- ln -s /opt/kubectx/kubectx /usr/local/bin/kubectx
    - curtin in-target --target=/target -- ln -s /opt/kubectx/kubens /usr/local/bin/kubens
    # Configure kubectl autocompletion, 'k' alias, and ~/.kube directory
    - curtin in-target --target=/target -- mkdir -p /home/k8sadmin/.kube
    - curtin in-target --target=/target -- chown -R 1000:1000 /home/k8sadmin/.kube
    - |
      curtin in-target --target=/target -- bash -c 'cat <<EOF >> /home/k8sadmin/.bashrc
      source <(kubectl completion bash)
      alias k=kubectl
      complete -o default -F __start_kubectl k
      EOF'
    # Increase inotify limits (prevents pod/kubelet crashes in local kind clusters)
    - curtin in-target --target=/target -- bash -c 'echo "fs.inotify.max_user_watches=524288" >> /etc/sysctl.conf'
    - curtin in-target --target=/target -- bash -c 'echo "fs.inotify.max_user_instances=512" >> /etc/sysctl.conf'
Use code with caution.

Why These Tools Are Included

• kubectl & helm (via Snap): Gives you the official Kubernetes CLI and Helm package manager directly from Canonical's maintained snaps without manually managing external GPG keys or apt repos.
• k9s: A terminal-based UI dashboard that makes inspecting pods, logs, events, and port-forwards dramatically faster than running raw kubectl commands.
• kubectx & kubens: Lets you switch between multiple clusters (kubectx prod-cluster) and namespaces (kubens kube-system) in one short command.
• kind + docker.io: Lets you spin up multi-node Kubernetes clusters locally inside Docker containers in ~30 seconds (kind create cluster), backed by the fs.inotify kernel tweaks so local nodes don't hit file-descriptor limits.
• Network & YAML Tools (dnsutils, tcpdump, socat, jq, yq): Essential for debugging CoreDNS resolution issues, port-forwarding, and slicing complex Kubernetes manifests.
• Shell Ergonomics (late-commands): Pre-creates ~/.kube, enables tab-completion for kubectl, and aliases k to kubectl with working autocomplete.
(Note: If you want to build an actual Kubernetes Worker/Control-Plane Node using kubeadm rather than a management workstation, you would swap the desktop tools for containerd, disable swap in storage: or late-commands, enable br_netfilter and ip_forward, and add the pkgs.k8s.io repository.)
Would you like to:
Add cloud-specific CLIs (AWS CLI + eksctl, Azure CLI, or Google Cloud SDK) to this workstation profileAdd GitOps/IaC tools like ArgoCD CLI, Flux, Terraform/OpenTofu, or Stern (multi-pod log tailing)Get a separate user-data template for Kubernetes cluster nodes (kubeadm + containerd)