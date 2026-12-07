# Pyinotify

* License          : MIT
* Project URL      : [http://github.com/seb-m/pyinotify](http://github.com/seb-m/pyinotify)
* This Fork's URL  : [http://github.com/keithbowes/pyinotify](http://github.com/keithbowes/pyinotify)
* Project Wiki     : [http://github.com/seb-m/pyinotify/wiki](http://github.com/seb-m/pyinotify/wiki)
* API Documentation: [https://seb.dbzteam.org/pyinotify/](https://seb.dbzteam.org/pyinotify/)


## Dependencies

* Python 3
* One of the following systems:

    * A Linux distro running Linux ≥ 2.6.27 (Linux 2.6.27 was released in 2008, so all Linux users
      surely have a compatible version).
    * FreeBSD  ≥ 14.4.
    * MacOS X or a BSD distribution (including versions of FreeBSD below 14.3) with
      [libinotify](https://github.com/libinotify-kqueue/libinotify-kqueue). For OpenBSD, make sure that /usr/local/lib/inotify is in $LD_LIBRARY_PATH, as `export LD_LIBRARY_PATH=/usr/local/lib/inotify:$LD_LIBRARY_PATH` in ~/.profile. Similarly, in MacOS `export DYLD_LIBRARY_PATH=/usr/local/lib:$DYLD_LIBRARY_PATH`.


## Install

### Get version 0.9.6 from PyPI and install it with `pip`

    # To install pip follow http://www.pip-installer.org/en/latest/installing.html
    $ python3 -m pip install pyinotify

### Alternatively, get the elephant fork

    $ python3 -m pip install pyinotify-elephant-fork

### Or install pyinotify directly from source

    $ make deps install

It can also be installed directly into somewhere in your PATH, if you only need the CLI and not the Python API.

## Watch a directory

Install pyinotify and run this command from a shell:

    $ pyinotify -v /my-dir-to-watch
