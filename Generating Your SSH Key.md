# Generating Your SSH Key

## General Information on PKI and MFA
  * [Public Key Infrastructure](http://en.wikipedia.org/wiki/Public-key_infrastructure)
  * [Multi-Factor Authentication](http://en.wikipedia.org/wiki/Multi-factor_authentication)

## PKI Do's and Don'ts:
  * **DO NOT** write your passphrase in a publicly-readable place.
  * **DO NOT** share your passphrase with anyone.
  * **DO NOT** use a blank passphrase.
  * **DO NOT** write your private key in a publicly-readable place.
  * **DO NOT** share your private key with anyone.
  * **DO** share your public key.

## Creating and Using Your Key:
  * Generate the keypair:
```bash
      $ cd ~/.ssh
      $ ssh-keygen -C "your.email.address@domain.tld" -f ./firstname-lastname
```
  * Configure your local SSH client to use the privatekey:
```bash
      $ echo "IdentityFile ~/.ssh/firstname-lastnme" >> ~/.ssh/config
```
