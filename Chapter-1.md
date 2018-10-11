# Chapter 1: Building Neovim

Building neovim from source was a simple process. We used Ubuntu.

First, we got the build prerequisites with

> sudo apt-get install ninja-build gettext libtool libtool-bin autoconf automake cmake g++ pkg-config unzip

Then we cloned with repository with

> git clone https://github.com/neovim/neovim

Then we build the source code with 

> cd neovim
> make
> sudo make install

To run neovim, you just type

> nvim

To run existing tests:

> cd ~/neovim
> make test

This runs 636 tests and takes about ten minutes. All the existing tests were successful.