There are two methods for installing Santa

## Package

For each release (after 0.8.5) we'll upload a package-in-a-dmg along with the tarball, though the package will not be signed. Mount the disk image, right click, choose Open, follow the instructions.

This package can also be distributed with Munki, Puppet (just the .pkg) or your management tool of choice. The package scripts, which only execute if installing to the root volume, will unload all Santa components before installing files (if necessary) and load all Santa components afterwards, including the GUI agent if a user is logged in.

If you're building Santa yourself and would like to generate your own package, the package is built using [TheLuggage](https://github.com/unixorn/luggage) and the Makefile and scripts are included in the `Conf/Package` directory.

## install.sh

This method is most appropriate if you're just testing on a couple of machines, particularly if you're building Santa yourself. Once you've downloaded a release tarball from the Releases page:

    cd <path-to-downloaded-tarball>
    tar xvjf santa-*.tar.bz2
    cd santa-*/conf
    sudo ./install.sh
