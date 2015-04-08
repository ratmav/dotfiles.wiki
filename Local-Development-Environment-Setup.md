# Local Development Environment Setup

_Tested on Ubuntu 14.04 LTS_

## Ruby and Bundler

### rbenv

  * Install dependencies:

```bash
      $ apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev
```
  * Install rbenv:

```bash
      $ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
      $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
      $ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
      $ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
      $ source ~/.bashrc
```

  * Install Ruby and Bundler:

```bash
      $ rbenv install ruby.version-patch
      # NOTE: Only use "global" to set the default Ruby version when a ".ruby-version" file is not present.
      $ rbenv global ruby.version-patch
      # NOTE: Bundler has to be installed for each new Ruby version.
      $ gem install bundler
      # NOTE: Every time new gems, etc. are installed, "rehash" MUST be called.
      $ rbenv rehash
```

  * A Note on rbenv and Binstubs:

    > Some gems include executable binaries, such as rails, rake, rspec, and pry. If the local environment has multiple versions of gems with executable binaries, Bundler will run the most recent version by default. To use the project-specific version of these gems, call `bundle exec <command>`. As a general rule, call gems using `bundle exec <command>` for all gems **except** for `rails`.

  * A Note on Starting New Projects with Different Rails Versions:

    > To create a new project in an environment with multiple versions of Rails installed:
      ```bash
$ gem install rails -v rails.version
$ cd path/to/workspace/
$ rails _rails.version_ new project_name
      ```

  * A Note on Changing Ruby Versions:

    > `rbenv shell ruby.version.patch` sets the Ruby version for the current terminal session.
 
    > `rbenv local ruby.version.patch` sets the Ruby the Ruby version for the current directory by writing a `.ruby-version` file.

    > `rbenv global ruby.version.patch` sets the default Ruby version, which is used when something like the `.ruby-version` file is not present.

  * **How to Clear out Gems**

```bash
    $ for i in `gem list --no-versions`; do gem uninstall -aIx $i; done && gem install bundler
```

## Node.js

### Install Node.js via NVM:

```bash
  $ curl https://raw.githubusercontent.com/creationix/nvm/v0.20.0/install.sh | bash
  $ source ~/.bashrc
```

### Install the latest stable version of Node.js:

```bash
  $ nvm install stable
  $ nvm alias default stable
```

### Install JSHint:

```bash
  $ npm -g install jshint
```