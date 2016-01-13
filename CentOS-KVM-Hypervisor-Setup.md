**NOTE**: Tested on CentOS 7. Assumes  running as `root`.

# KVM Installation

## Verify the CPU and BIOS KVM Support

```bash
$ egrep -c '(vmx|svm)' /proc/cpuinfo
```
>**NOTE**:Output should be “1” or greater. 

## Install Packages

```bash
$ yum install -y qemu-kvm libvirt libvirt-python libguestfs-tools virt-install
```

## Enable and Start `libvirt`

```bash
$ systemctl enable libvirtd && systemctl start libvirtd
```

## Verify Kernel Modules

```bash
$ lsmod | grep kvm
```
>**NOTE**: Should see results for `kvm` and `kvm_intel` (on Intel hardware).

## Bridge Interface

### Bridge Wired Ethernet Interface

**NOTE**: Assumes wired interface's identifier is `em1`. Verify the identifier for the interface being bridged via `ip addr show`.

Add `BRIDGE=br0` to the end of `/etc/sysconfig/network-scripts/ifcfg-em1`.

### Create Bridge Interface

Add the following to `/etc/sysconfig/network-scripts/ifcfg-br0`:

>```bash
DEVICE="br0"
BOOTPROTO="dhcp"
IPV6INIT="yes"
IPV6_AUTOCONF="yes"
ONBOOT="yes"
TYPE="Bridge"
DELAY="0"
```

## Enable Network Forwarding

Add `net.ipv4.ip_forward = 1` to `/etc/sysctl.conf`, then read the configuration:

```bash
$ sysctl -p /etc/sysctl.conf
```

## Restart Network Manager

```bash
$ systemctl restart NetworkManager
```
>**NOTE**: For the bridge to be usable (not empty) for guests, a reboot may be required. YMMV.