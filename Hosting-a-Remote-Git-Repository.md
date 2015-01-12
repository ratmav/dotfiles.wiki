* On the **remote** host, create the "git" user:

```bash
     $ sudo adduser git
```

* On the **remote** host, create a directory to hold your repositories:

```bash
     $ sudo mkdir /var/git_repositories
     $ sudo chown git:git /var/git_repositories/
```

* On your **local** host, create a repository:

```bash
     $ mkdir project_directory && cd project_directory
     $ git init
     $ git add *
     # Now is a good time to configure any aliases you have per project, etc.
     $ git commit -m "initial commit"
```

* On the **remote**, create repository:

```bash
     $ sudo su git
     $ cd /var/git_repositories
     $ mkdir project_name.git
     $ cd project_name.git
     $ git --bare init
     $ git config core.sharedrepository 1
     $ git config receive.denyNonFastforwards true
     $ find objects -type d -exec chmod 02770 {} \;
     $ exit
```
  
* Create master on your **local** host and push to the **remote** host:

```bash
     $ cd project_repository
     $ git remote add origin ssh://git@your.server.ip/var/git_repositories/project_name.git
     $ git push origin master
```