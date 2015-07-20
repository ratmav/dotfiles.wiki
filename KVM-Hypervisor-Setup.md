# KVM Hypervisor Setup

_Tested on Ubuntu 12.04 and 14.04_

### Verify the CPU and BIOS configuration will support KVM.

>```bash
$ egrep -c '(vmx|svm)' /proc/cpuinfo
```
>>**Note**:Output should be “1” or greater. 

>```bash
$ sudo apt-get install cpu-checker
$ sudo kvm-ok
```
>>**Note**: Output should read “INFO: /dev/kvm exists. KVM acceleration can be used.”

>```bash
$ uname -m
```
>>**Note**: Output should read “x86_64.”

### Install Packages

>```bash
$ sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
```

### Join Required Groups

>```bash
$ sudo adduser `id -un` libvirtd
$ sudo adduser `id -un` kvm
```
>>**Note**: BACKTICKS, NOT QUOTES.

>>**Note**: Log out and back in for group associations to take effect. 

### Bridge Interface

>```bash
$ sudo vi /etc/network/interfaces
```
>>Example file **before**:
>>>```bash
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
>>Example file **after**:
>>>```bash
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
>>>>**Note**: The bridge uses eth0’s original IP.

### Test the Bridge

>```bash
$ sudo ifup --no-act br0
```
>>**Note**: Expected output: 
>>>```bash
run-parts  /etc/network/if-pre-up.d
ip addr add 192.168.1.10/255.255.255.0 broadcast 192.168.1.255    dev br0 label br0
ip link set dev br0   up
 ip route add default via 192.168.1.1  dev br0 
run-parts  /etc/network/if-up.d
```

### Restart the Hypervisor

>```bash
$ sudo shutdown -r now
```

### Locally Install [Virtual Machine Manager](https://virt-manager.org/)

>```bash
$ sudo apt-get install virt-manager
```

#### Connecting to a Hypervisor Over SSH

>“File” 
>> “Add Connection”
>>>Check “Connect to remote host”
>>>>“Method:” = SSH
>>>>“Username:” = your SSH username
>>>>“Hostname:” = the host machine’s IP and port (xxx.xxx.xxx.xxx:XXXX)

#### Creating Local ISO Storage

>Transfer the guest OS installation .iso image to the hypervisor 
>Add the storage pool to the HOST from the Virtual Machine Manager GUI on the CONTROL machine
>>Right-click the host machine’s name in the panel.
>>“Details” 
>>>> “Storage” Tab 
>>>>> green plus button in bottom left:
>>>>>>“Add Storage Pool” Dialog:
>>>>>>>“Name:” = kvm_storage
>>>>>>>“Type:” = “dir: Filesystem Directory”
>>>>>>>Click “”Forward”
>>>>>>>“Target Path”: /path/to/your/kvm_storage

>Move the .iso to ~/kvm_storage on the hypervisor.

#### Configure the VM to Start at Boot

>```bash
$ virsh -c qemu:///system list
$ virsh -c qemu:///system autostart <VM NAME />
```