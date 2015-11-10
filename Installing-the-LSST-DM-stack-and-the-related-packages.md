# LSST DM Stack

## Installing the stack
There are several way to install the LSST DM stack,they are documented in the [LSST Confluence documentation](https://confluence.lsstcorp.org/display/LSWUG/LSST+Stack+Installation). Unless you are absolutely needing the bleeding edge version of the stack (from the master branch) we recommend to stick to the official tagged versions and to use either the [CernVM-FS distribution](https://github.com/airnandez/lsst-cvmfs) or the binary distribution using [conda](https://community.lsst.org/t/installing-lsst-stack-binaries-with-conda-screencast/361).

## Configuring the stack
If we assume that the stack is installed in _install_dir_ : 

    source install_dir/loadLSST.bash    # assuming that you are in a bash shell

# Installing extra packages

In order to process images, we at least need to get the package specific to the telescope / camera in use. Up to now these packages are not distributed with the standard stack. We will use the CFHT/Megacam package as an example

    mkdir my_packages
    cd my_packages
    git clone https://github.com/lsst/obs_cfht.git
    cd obs_cfht

