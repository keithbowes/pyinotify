# Pyinotify Community Edition

* License          : MIT
* Project URL      : [http://github.com/keithbowes/pyinotify](http://github.com/keithbowes/pyinotify)


## Dependencies

* Python 3
* One of the following systems:

    * A Linux distro running Linux ≥ 2.6.27 (Linux 2.6.27 was released in 2008, so all Linux users
      surely have a compatible version).
    * FreeBSD  ≥ 14.4.
    * MacOS X or a BSD distribution (including versions of FreeBSD below 14.3) with
      [libinotify](https://github.com/libinotify-kqueue/libinotify-kqueue). For OpenBSD, make sure that /usr/local/lib/inotify is in $LD_LIBRARY_PATH, as `export LD_LIBRARY_PATH=/usr/local/lib/inotify:$LD_LIBRARY_PATH` in ~/.profile. Similarly, in MacOS `export DYLD_LIBRARY_PATH=/usr/local/lib:$DYLD_LIBRARY_PATH`.


## Install

### Get from PyPI and install it with `pip`

    $ python3 -m ensurepip
    $ python3 -m pip install pyinotifyce

### Or install pyinotify directly from source

    $ make deps install

It can also be installed directly into somewhere in your PATH, if you only need the CLI and not the Python API.

## Developing an application

The Python API provided here can be easily used to make Python scripts to meet your needs. Look in python3/examples for examples.

## Watch a directory

To watch a directory with the CLI, install pyinotify and run this command from a shell:

    $ pyinotify -v /my-dir-to-watch

For something slightly more advanced:
```sh
# Scan downloads for viruses.
mkdir -p $HOME/tmp/quarantine
pyinotify -e IN_CREATE,IN_MODIFY,IN_MOVED_TO -f -n pathname -r $(xdg-user-dir DOWNLOAD) | \
    while IFS='' read -r file; do
        clamscan "$file" --bell --move="$HOME/tmp/quarantine" --quiet
        test $? -eq 1 && notify-send "Virus detected: $file"
    done &
```
