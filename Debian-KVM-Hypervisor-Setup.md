**NOTE**: Tested on Debian 8. Assumes user w/ admin rights and a 64-bit CPU w/ virtualization extensions enabled via BIOS.

# KVM Installation

## Install Packages

```bash
$ sudo apt-get install qemu-kvm libvirt-bin virtinst bridge-utils
```

## Join Required Groups

```bash
$ sudo adduser `id -un` libvirt
$ sudo adduser `id -un` kvm
```

>**NOTE**: Backticks, NOT quotes. Log out and back in for group associations to take effect. 

## Bridge Interface (`/etc/network/interfaces`)

### DHCP

```shell
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

allow-hotplug eth0
iface eth0 inet manual
  post-up ifup br0 # To bring bridge up on reboot.

iface br0 inet dhcp
  bridge_ports eth0
  bridge_stp off
  bridge_waitport 0
  bridge_fd 0
```

## Test the Bridge

```bash
$ sudo ifup br0
$ ping google.com # lol.
```

# References

The very lovely [Debian documentation](https://wiki.debian.org/BridgeNetworkConnections).