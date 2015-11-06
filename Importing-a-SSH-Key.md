# For a Regular User on a Remote Server

**NOTE**: Assumes an `ubuntu` user, e.g. the admin user on an Ubuntu 14.04 LTS EC2 instance.

* Create the ubuntu user's `authorized_keys` file on the **remote server** if it doesn't exist:

```bash
    # Assumes shell access as the ubuntu user.
    $ cd ~/
    $ mkdir .ssh
    $ touch ~/.ssh/authorized_keys
    $ exit
```

* Copy the new key from your **local host** to the **remote server**:

```bash
    $ scp /path/to/new/key.pub ubuntu@remote.origin.ip:/home/ubuntu/
```

* Import the new public key into the 'ubuntu' user's list of authorized_keys on the remote server:

```bash
    # Assumes shell access as the ubuntu user.
    $ sudo mv ~/key.pub /home/ubuntu
    $ sudo chown ubuntu:ubuntu /home/ubuntu/key.pub
    $ sudo su ubuntu
    $ cat ~/key.pub >> ~/.ssh/authorized_keys
    $ rm -f ~/key.pub
    $ exit
```

# On a Privately Maintained Git Server

* Enable shell access for Git user on the **remote origin** (See [Hosting a Remote Git Repository](Hosting a Remote Git Repository) for more information.):	

```bash
    $ sudo vi /etc/passwd
    # Change the line for the "git" user from "git:x:1001:1001:,,,:/home/git:/usr/bin/git-shell"
    # to "git:x:1001:1001:,,,:/home/git:/bin/bash".
```

* Create the git user's `authorized_keys` file on the **remote origin** if it doesn't exist:

```bash
    $ sudo su git
    $ cd ~/
    $ mkdir .ssh
    $ touch ~/.ssh/authorized_keys
    $ exit
```

* Copy the new key from your **local host** to the **remote origin**:

```bash
    $ scp -P 8888 /path/to/user/key.pub remote-origin-user@remote.origin.ip:/home/remote-origin-user
```

* Import the user's public key into the `git` user's authorized keys on the **remote origin**:

```bash
    # After connecting to the remote origin via SSH...
    $ sudo mv ~/key.pub /home/git
    $ sudo chown git:git /home/git/key.pub
    $ sudo su git
    $ cat ~/key.pub >> ~/.ssh/authorized_keys
    $ rm -f ~/key.pub
    $ exit
```

* Disable shell access for Git user on the **remote origin**:	

```bash
    $ sudo vi /etc/passwd
    # Change the line for the "git" user from "git:x:1001:1001:,,,:/home/git:/bin/bash"
    # to "git:x:1001:1001:,,,:/home/git:/usr/bin/git-shell".
```