### Create the Remote Git User

>```bash
$ sudo adduser git
```

### Create the Remote Storage Directory

>```bash
$ sudo mkdir /var/git_repositories
$ sudo chown git:git /var/git_repositories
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
$ cd /var/git_repositories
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
$ cd <PROJECT DIRECTORY />
$ git remote add origin ssh://git@your.domain.name/var/git_repositories/<PROJECT NAME />.git
$ git push origin master
```