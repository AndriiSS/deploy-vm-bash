# **Setup Self-Hosted VMs for a Kubernetes Cluster**

This repository contains the `deploy-vm-u26` script and Netplan configuration files (`cp0.yml`, `w0.yml`, `w1.yml`, and `U26.yml`) to provision KVM/libvirt virtual machines for a Kubernetes cluster.
The `rp` file (root password) and `id_ed25519.pub` (SSH public key) are required by the script and are not stored in the repository; create them before running the deployment.

## **Installation Steps**

1. **Prepare an SSH key pair** (if you do not already have one) and ensure `~/.ssh/id_ed25519.pub` exists. Note that `deploy-vm-u26` currently references `/home/andrii/.ssh/id_ed25519.pub` - update that path in the script.

2. **Install the QEMU/KVM virtualization stack** (`libvirt`, `qemu-kvm`, `virt-install`, and `qemu-img`) and verify the `default` libvirt network exists.

3. **Configure SSH aliases on the host:**
```bash
vim ~/.ssh/config
```
```bash
<...>
Host cp0
  HostName 192.168.122.10
  User ubuntu
  IdentityFile ~/.ssh/id_ed25519

Host w0
  HostName 192.168.122.100
  User ubuntu
  IdentityFile ~/.ssh/id_ed25519

Host w1
  HostName 192.168.122.101
  User ubuntu
  IdentityFile ~/.ssh/id_ed25519
```
This allows ssh to VM by just specifying VM's alias: `ssh cp0`.

4. **Review the network configuration files:** 
`cp0.yml` (192.168.122.10/24), `w0.yml` (192.168.122.100/24), and `w1.yml` (192.168.122.101/24) are already provided for each node. `U26.yml` (192.168.122.222/24) is used when running `deploy-vm-u26` without arguments. Adjust IP addresses, routes, or interface names (`enp1s0`) if your environment requires it.
```yaml
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.122.10/24 # control plane 0
#        - 192.168.122.100/24 # worker node 0
#        - 192.168.122.101/24 # worker node 1
      routes:
        - to: default
          via: 192.168.122.1
      nameservers:
        addresses:
          - 192.168.122.1
```

5. **Customize `deploy-vm-u26` if needed.** 
Adjust IMAGENAME, VMSOURCE, TARGET_DISK_SIZE (default 20G), --memory (default 4096), --vcpus (default 2), or the clouduser-ssh-key path before running the script.

6. **Run deploy-vm-u26 for each VM.** 
Because `--console pty,target.type=serial` attaches to the VM console, run each command in its own terminal session:
```bash
#control plane
sudo ./deploy-vm-u26 cp0 

#worker node 0
sudo ./deploy-vm-u26 w0  

#worker node 1
sudo ./deploy-vm-u26 w1 
```

7. **Log in, set the hostname, and power off each VM.** 
At the console login prompt, log in as root using the password from `rp`, set the matching hostname, and power off the VM:
```bash
# ubuntu login: root
# Password: <from rp file>
hostnamectl set-hostname cp0
#hostnamectl set-hostname w0
#hostnamectl set-hostname w1
systemctl poweroff
```
**If the VM restarts on the first shutdown instead of powering off, run systemctl poweroff again once it finishes booting.**

8. **Start the VMs.** 
```bash
sudo virsh start cp0
sudo virsh start w0
sudo virsh start w1
```

9. **Add host entries to /etc/hosts on the host and VMs.** 
`sudo vim /etc/hosts`
```text
192.168.122.10    cp0
192.168.122.100    w0
192.168.122.101    w1
```

10. **If previous steps were done properly you should be able to ssh to each VM just like this:** 
```bash
ssh cp0
ssh w0
ssh w1
```

