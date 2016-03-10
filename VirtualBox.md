# All SSL Certificates are Expiring

This is probably due to the VM syncing it's clock with host hardware, and running into problems. Time sync is an ongoing virtualization issue. The fix here is to just disable guest sync with the host clock:

```bash
VBoxManage setextradata "VM name" "VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled" 1
```