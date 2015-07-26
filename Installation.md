Installing TUI to your system is an easy task:

It is highly recommended to place the application directory inside: **/usr/src**

Either download and extract the zipfile or download the source using git.

Either way after that, change to the created directory (eg: /usr/src/tui) and for best results (at least on both: arch & fedora), i recommend to run this:

    ./configure --prefix=/ --datarootdir=/usr/share
    make
    su -c "make install"

At any later time, if you want to uninstall TUI:

    su
    cd /usr/src/tui
    make uninstall

Optionally you could remove the source as well, by doing these steps afterwards:

    cd ..
    rm -fr tui