### Create the Remote Git User

>```bash
$ sudo adduser git
```

### Create the Remote Storage Directory

>```bash
$ sudo su git
$ cd ~/
$ mkdir repositories
```

### Create the Local Repository

>```bash
$ cd <PROJECT DIRECTORY />
$ git init
$ git add *
$ git commit -m “initial commit"
```

### Initialize the Remote Repository

>```bash
$ sudo su git
$ cd ~/repositories
$ mkdir <PROJECT NAME />.git
$ cd <PROJECT NAME />.git
$ git --bare init
$ git config core.sharedrepository 1
$ git config receive.denyNonFastforwards true
$ find objects -type d -exec chmod 02770 {} \;
$ exit
```
  
### Push Local to Remote

>```bash
# NOTE: Done on local machine; everything else is done on remote host.
$ cd <PROJECT DIRECTORY />
$ git remote add origin ssh://git@your.domain.name/home/git/repositories/<PROJECT NAME />.git
$ git push origin master
```

### Disable/Enable Shell Git Shell Access

>```bash
$ sudo vi /etc/passwd
```
>>Change the `git` user's shell from `/bin/bash` to `/usr/bin/git-shell` to disable, vice versa to enable.