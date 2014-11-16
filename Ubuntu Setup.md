# Ubuntu Setup

## RVM and Ruby Installation:
  * Install RVM:
```bash
      $ curl -#L https://get.rvm.io | bash -s stable --autolibs=3 --auto-dotfiles
      $ source $HOME/.rvm/scripts/rvm
```
  * Install Ruby using RVM:
```bash
      $ rvm install ruby-version.number
      $ rvm use version.number
```
  * Create gemset, etc.:
```bash
      $ rvm use version.number@project_name --create
```
