**Note**: USE AT YOUR OWN RISK!

### Modify the Sudoers File:

>```bash
$ sudo visudo
```

>#### Add the Following

>>```bash
# Passwordless sudo for your-user
your-user ALL=(ALL) NOPASSWD: ALL
```