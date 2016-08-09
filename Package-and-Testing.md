## Package

For each version released, a package-in-a-dmg along with a source tarball is hosted with this repository [here](https://github.com/google/santa/releases).

This package can also be distributed with Munki, Puppet (just the .pkg) or your management tool of choice. The package scripts, which only execute if installing to the root volume, will unload all Santa components before installing files (if necessary) and load all Santa components afterwards, including the GUI agent if a user is logged in.

If you're building Santa yourself and would like to generate your own package, the package is built using [TheLuggage](https://github.com/unixorn/luggage) and the Makefile and scripts are included in this repository in the [`Conf/Package`](https://github.com/google/santa/tree/master/Conf/Package) directory.

## install.sh

The script provided [here](https://github.com/google/santa/blob/master/Conf/install.sh) is appropriate if you're just testing on a couple of machines, particularly if you're building Santa yourself. Once you've downloaded a release tarball from the Releases page:

    cd <path-to-downloaded-tarball>
    tar xvjf santa-*.tar.bz2
    cd santa-*/conf
    sudo ./install.sh
