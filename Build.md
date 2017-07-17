     sudo apt-get install texinfo gettext elfutils libdw-dev libjson0 libjson0-dev libncurses-dev
     git clone git://sourceware.org/git/systemtap.git
     # or https://sourceware.org/systemtap/ftp/releases/
     cd systemtap
     PKG_CONFIG=/usr/bin/pkg-config ./configure --prefix=<path to install folder>
     make
     make install
