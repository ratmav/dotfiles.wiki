*NOTE*: Tested on Ubuntu and Debian derivatives.

# Install Dependencies

```bash
$ sudo apt-get install libncurses5-dev libgnome2-dev libgnomeui-dev \
                       libgtk2.0-dev libatk1.0-dev libbonoboui2-dev \
                       libcairo2-dev libx11-dev libxpm-dev libxt-dev \
                       python-dev ruby-dev git checkinstall
```

# Remove Installed `vim` Packages
    
```bash
$ sudo apt-get remove vim vim-runtime gvim
```

# Clone and Build Vim

```bash
$ git clone git@github.com:vim/vim.git
$ cd ./vim
$ ./configure --with-features=huge \
              --enable-multibyte \
              --enable-rubyinterp \
              --enable-pythoninterp \
              --with-python-config-dir=/usr/lib/python2.7/config \
              --enable-perlinterp \
              --enable-luainterp \
              --enable-gui=gtk2 --enable-cscope --prefix=/usr
$ make VIMRUNTIMEDIR=/usr/share/vim/vim74
$ sudo checkinstall
```

# Set Vim as the Default Editor

```bash
$ sudo update-alternatives --install /usr/bin/editor editor /usr/bin/vim 1
$ sudo update-alternatives --set editor /usr/bin/vim
$ sudo update-alternatives --install /usr/bin/vi vi /usr/bin/vim 1
$ sudo update-alternatives --set vi /usr/bin/vim
```

# Verify Installation

```bash
$ vim --version | less
```