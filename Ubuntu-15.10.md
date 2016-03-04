# Fix `gnome-keyring`

In 15.10, and perhaps earlier versions, `gnome-keyring` doesn't appear to be working properly. Add the following to `~/.bashrc` and it should take care of it:

>```bash
eval `/usr/bin/gnome-keyring-daemon --start --components=pkcs11,secrets,ssh,gpg`
export SSH_AUTH_SOCK
export GPG_AGENT_INFO
```