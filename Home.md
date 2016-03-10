# Welcome to the Dotfiles wiki!

## General

### SSH

* [[ Generating Your SSH Key | Generating Your SSH Key ]]
* [[ Importing a SSH Key | Importing a SSH Key ]]

### Vim

* [[ Building Vim from Source | Building Vim from Source ]]
* [[ Vim Tricks | Vim Tricks ]]

### [Git](https://git-scm.com/book/en/v2)

* [[ Git Remote Origin Setup | Git Remote Origin Setup ]]
* [[ Local Git Setup Tips | Local Git Setup Tips ]]
* [[ Working with Branches | Working with Branches ]]
* [[ Hard-Hat Rebasing | Hard-Hat Rebasing ]]

## Development

## Ruby

* [[ Rbenv and Ruby Setup | Rbenv and Ruby Setup ]]

### Javascript

#### Node.js

* [[ NVM and Node.js Setup | NVM and Node.js Setup ]]

## Operations

### [Ansible](http://docs.ansible.com/ansible/index.html)

* [[ Setup | Ansible Setup ]]
* [[ Encrypting Secrets with Vault | Encrypting Secrets with Vault ]]

### [AWS](https://aws.amazon.com/documentation/)

### Systems Administration

* [[ Passwordless Sudo | Passwordless Sudo ]]
* [[ ClamAV | ClamAV ]]

#### Virtualization

##### KVM

###### Hypervisor Setup

* [[ Ubuntu | Ubuntu KVM Hypervisor Setup ]]
* [[ CentOS | CentOS KVM Hypervisor Setup ]]

###### [[ Using KVM | Using KVM ]]

##### [Docker](https://docs.docker.com/)

* [[ Installing Docker | Installing Docker ]]
* [[ Using Docker | Using Docker ]]
* [[ Private Registry Build Log | Private Registry Build Log ]]

##### Quirks

##### [[ VirtualBox | VirtualBox ]]

###### All SSL Certificates are Expiring

This is probably due to the VM syncing it's clock with host hardware, and running into problems. Time sync is an ongoing virtualization issue. The fix here is to just disable guest sync with the host clock:

```bash
VBoxManage setextradata "VM name" "VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled" 1
```

## Random Quirks

* [[ Ubuntu 15.10 | Ubuntu 15.10 ]]