**NOTE**: Tested on Ubuntu 12.04 and 14.04. Assumes a `deployment-user` with admin rights.


# KVM Installation

## Verify the CPU and BIOS KVM Support

```bash
$ egrep -c '(vmx|svm)' /proc/cpuinfo
```
>**NOTE**:Output should be “1” or greater. 

```bash
$ sudo apt-get install cpu-checker
$ sudo kvm-ok
```
>**NOTE**: Output should read “INFO: /dev/kvm exists. KVM acceleration can be used.”

```bash
$ uname -m
```
>**NOTE**: Output should read “x86_64.”

## Install Packages

```bash
$ sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
```

## Join Required Groups

```bash
$ sudo adduser `id -un` libvirtd
$ sudo adduser `id -un` kvm
```

>**NOTE**: Backticks, NOT quotes. Log out and back in for group associations to take effect. 

## Bridge Interface

```bash
$ sudo vi /etc/network/interfaces
```
>Example file **before**:
>>```bash
# The loopback network interface
auto lo
iface lo inet loopback
# The primary network interface
auto eth0
iface eth0 inet static
        address 192.168.0.100
        netmask 255.255.255.0
        network 192.168.0.0
        broadcast 192.168.0.255
        gateway 192.168.0.1
        dns-nameservers 8.8.8.8 8.8.4.4
```

>Example file **after**:
>>```bash
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).
# The loopback network interface
auto lo
iface lo inet loopback
# The primary network interface
auto eth0
iface eth0 inet manual
auto br0
iface br0 inet static
        address 192.168.0.100
        network 192.168.0.0
        netmask 255.255.255.0
        broadcast 192.168.0.255
        gateway 192.168.0.1
        dns-nameservers 8.8.8.8 8.8.4.4
        bridge_ports eth0
        bridge_fd 9
        bridge_hello 2
        bridge_maxage 12
        bridge_stp off
```
>>>**NOTE**: The bridge uses eth0’s original IP.

## Test the Bridge

```bash
$ sudo ifup --no-act br0
```

>**NOTE**: Expected output: 
>>```bash
run-parts  /etc/network/if-pre-up.d
ip addr add 192.168.1.10/255.255.255.0 broadcast 192.168.1.255    dev br0 label br0
ip link set dev br0   up
 ip route add default via 192.168.1.1  dev br0 
run-parts  /etc/network/if-up.d
```

## Restart the Hypervisor

```bash
$ sudo shutdown -r now
```

# Create Storage Pools

## Define Storage Pools

<pre>
$ virsh pool-define-as isos dir - - - - "/home/deployment-user/kvm_storage/isos"
$ virsh pool-define-as images dir - - - - "/home/deployment-user/kvm_storage/images"
</pre>

## Create Directories

<pre>
$ mkdir /home/deployment-user/kvm_storage
$ virsh pool-build isos # Bootable OS ISO images go here.
$ virsh pool-build images # Guest disk images, including "golden" images go here.
</pre>

## Autostart Storage Pools

<pre>
$ virsh pool-autostart isos
$ virsh pool-autostart images
</pre>

## Start Storage Pools

<pre>
$ virsh pool-start isos
$ virsh pool-start images
</pre>

## Copy "Gold" Images

* Gold VM images (*ubuntu-14-04*, etc.) go in @/home/deployment-user/kvm_storage/images@.
* Bootable OS install ISO images go in @/home/deployment-user/kvm_storage/isos@.

**NOTE**: Any files moved into the `kvm_storage/images` or `kvm_storage/isos` directories will be automagically chwon'd by root.