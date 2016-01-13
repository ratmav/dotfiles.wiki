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

* Gold VM images (`*.img`) go in `/home/deployment-user/kvm_storage/images`.
* Bootable OS install ISO images go in `/home/deployment-user/kvm_storage/isos`.

**NOTE**: Any files moved into the `kvm_storage/images` or `kvm_storage/isos` directories will be automagically chwon'd by root.