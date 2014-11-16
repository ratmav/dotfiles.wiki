# Generating Your SSH Key

## General Information on PKI and MFA
  * [Public Key Infrastructure](http://en.wikipedia.org/wiki/Public-key_infrastructure)
  * [Multi-Factor Authentication](http://en.wikipedia.org/wiki/Multi-factor_authentication)

## PKI Do's and Don'ts:
  * **DO NOT WRITE YOUR PASSPHRASE IN A PUBLICLY READABLE PLACE.**
  * **DO NOT SHARE YOUR PASSPHRASE WITH ANYONE.**
  * **DO NOT SHARE YOUR PRIVATE KEY WITH ANYONE!**
  * **DO, however, share your public key.**

## Creating and Using Your Key:
  * Generate the keypair:
```bash
      $ cd ~/.ssh
      $ ssh-keygen -C "your.email.address@domain.tld" -f ./firstname-lastname
```
    **DO NOT USE A BLANK PASSPHRASE.**
  * Configure your local SSH client to use the privatekey:
```bash
      $ echo "IdentityFile ~/.ssh/firstname-lastnme" >> ~/.ssh/config
```
