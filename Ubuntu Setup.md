# Ubuntu Setup

## RVM and Ruby Installation:
  * Install dependencies:
```bash
      $ sudo apt-get install git curl patch build-essential
```
  * Install RVM:
```bash
      $ curl -#L https://get.rvm.io | bash -s stable --autolibs=3 --auto-dotfiles
      $ source $HOME/.rvm/scripts/rvm
```
  * Install Ruby 2.1.4 using RVM:
```bash
      $ rvm install ruby-2.1.4
      $ rvm use 2.1.4
```
  * Create gemset, etc.:
```bash
      $ rvm use 1.9.3@project_name --create
```
