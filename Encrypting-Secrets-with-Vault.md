**NOTE**: There is a weakness with this approach - the private SSH key used for the clone can't have a passphrase. There are probably ways to work around this, but it may be a simpler approach to just clone as the user Ansible is connecting as (with your forwarded SSH key), then `mv` and `chown` the source as needed.

## Problem

Ansible can be configured (and is in the `ansible.cfg.template` file) to forward user's SSH key for use on remote hosts. This works fine for running commands remotely where said key is authorized, but the situation becomes more complex when multiple users are involved. Consider the situation where Ansible is connecting as `root` or an admin user, but the application should be running under another user with lowered privileges. This non-admin user, especially if it's freshly  created as part of a deployment process, won't have a key that is authorized to pull code from remote repositories.

## Solution

Ansible has a feature called [Ansible Vault](http://docs.ansible.com/ansible/playbooks_vault.html), which can be used to encrypt Ansible YAML files. This includes private SSH keys. So, instead of keeping a copy of a private SSH key in the playbook repository, the key is stored with any other relevant variables in an encrypted YAML file. The file is decrypted when running associated playbooks using a passphrase.

# Example

## Task to Copy an Encrypted Private Key

### Directory Structure

ansible
>playbooks
>roles
>>add-key
>>>tasks
>>>>main.yml

>vars
>>key.yml

### `add-key` Task

`ansible/playbooks/add-key/tasks/main.yml`

```bash
- include_vars: vars/key.yml
- name: Ensure .ssh directory exists.
  file:
    dest: "{{ key_file | dirname }}"
    mode: 0700
    owner: application-user
    group: application-user
    state: directory
- name: Install ssh key
  copy:
    content: "{{ ssh_key }}"
    dest: "{{ key_file }}"
    mode: 0600
    owner: application-user
    group: application-user
```

### `key.yml`

```bash
ssh_key: |
  -----BEGIN RSA PRIVATE KEY-----
  ...
  -----END RSA PRIVATE KEY-----
key_file: /home/user/.ssh/id_rsa
```

## Create and Modify `key.yml`

```bash
$ ansible-vault create ansible/playbooks/vars/key.yml
$ ansible-vault modify ansible/playbooks/vars/key.yml
```

## Run the Playbook

```bash
$ ansible-playbook your-playbook.yml --ask-vault-pass
```
>**NOTE**: You will be prompted for the passphrase when the playbook starts to run. If the value entered for the passphrase is wrong, the task that uses the decrypted data will fail.

# Cleanup

Since this is an automated process, it's probably best to remove the key from the remote host after using it. Look at Ansible's [file module](http://docs.ansible.com/ansible/file_module.html) for more details.