Installing TUI to your system is an easy task:

Either download and extract the zipfile or download the source using git.

Either way after that, change to the created directory and for best results (arch,fedora), i recommend to run this:

    ./configure --prefix=/ --datarootdir=/usr/share
    make
    su -c "make install"