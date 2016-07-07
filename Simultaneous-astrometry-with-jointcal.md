The jointcal package allows to simultaneously fit an astrometric solution on a set of overlapping images plus an external reference catalog. jointcal is using the WCS from the calibrated exposures (calexp) computed by the processCcd task and is producing a set of updated WCS which can in turn be used as input for image coaddition.

## Installing joincal
We need to install jointcal itself and its interface to the sparse matrix algebra package cholmod - jointcal_cholmod

    cd some_directory/my_packages
    git clone https://github.com/lsst/jointcal.git
    git clone https://github.com/lsst/jointcal_cholmod.git
    cd jointcal_cholmod
    setup -k -r .
    scons opt=3
    eups declare -r . -t your_username
    cd ../jointcal
    setup -k -r .
    scons opt=3
    eups declare -r . -t your_username
    setup jointcal -t your_username

## Running jointcal

    jointcal.py output --output output/coadd_dir @filter.list --config sourceFluxField="base_CircularApertureFlux_17_0"

where the sourceFluxField configuration parameter corresponds to one of the aperture photometry available in the calexp source catalog and filter.list contains the list of visits to be considered for a given filter. 

jointcal is automatically running on every visit/ccd entering in a given tract and present in the filter.list file. A different set of updated WCS will be generated for each tract.
