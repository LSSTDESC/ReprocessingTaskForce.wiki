The meas_extensions_shapeHSM package installation is not straight forward as it requires two dependencies which require a special installation procedure : tmv and galsim

## Installing tmv

    cd $SOME_DIR/my_packages
    git clone https://github.com/lsst/tmv
    cd  tmv/upstream
    tar -xvzf tmv0.72.tar.gz
    cd tmv0.72
    scons install PREFIX=$SOME_DIR/my_packages/tmv
    eups declare -r . -t your_login_name

## Installing galsim

    cd $SOME_DIR/my_packages
    git clone https://github.com/lsst/galsim
    cd  galsim/upstream
    tar -xvzf GalSim-v1.2.tar.gz
    cd GalSim
    scons install PREFIX=$SOME_DIR/my_packages/galsim
    cd ../..
    cp -r upstream/GalSim/include include
    eups declare -r . -t your_login_name

## Installing meas_extensions_shapeHSM

    cd $SOME_DIR/my_packages
    git clone https://github.com/lsst/meas_extensions_shapeHSM
    cd meas_extensions_shapeHSM
    setup -k -r .
    scons opt=3
    eups declare -r . -t your_login_name