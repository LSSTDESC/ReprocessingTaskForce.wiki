## Datasets

CFHT images can be downloaded from the [cadc portal](http://www2.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/search/?collection=CFHT&noexec=true#queryFormTab)

Two download configuration files corresponding to Abell 1835 (14:01:02 - +02:48:44) and Abell 2261 (17:22:28 - +32:06:32) are available in [github](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/tree/master/datasets/cfht-clusters) 

in order to download them:

    wget --content-disposition -i FILE_NAME 

### Abell 2261

|Visit  |Pos| Filter  | Remarks   |
|-------|---|---------|-----------|
|757096 | 1 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757097 | 1 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10
|757098 | 1 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757099 | 1 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757100 | 2 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757101 | 2 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757102 | 2 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757103 | 2 |r.MP9601 |dead amp : 0,11 - dead CCD : 7,9,10|
|757104 | 1 |g.MP9401 |dead amp : 0,11 - dead CCD : 7,9,10|
|757105 | 1 |g.MP9401 |dead amp : 0,11 - dead CCD : 7,9,10|
|757227 | 2 |g.MP9401 |dead amp : 0,11 - dead CCD : 7,9,10|
|757228 | 2 |g.MP9401 |dead amp : 0,11 - dead CCD : 7,9,10|
|806305 | 1 |r.MP9601 |
|806306 | 1 |r.MP9601 |
|806307 | 1 |r.MP9601 |
|806308 | 1 |r.MP9601 |
|806309 | 1 |g.MP9401 |
|806310 | 1 |g.MP9401 |
|806314 | 2 |g.MP9401 |
|806315 | 2 |g.MP9401 |
|806316 | 2 |r.MP9601 |
|806317 | 2 |r.MP9601 |
|806318 | 2 |r.MP9601 |
|806319 | 2 |r.MP9601 |

## Image reduction 

The fist step of the image reduction in DM stack is the processCcd command line task. Assuming that the stack is installed according to the [[Installing the LSST DM stack and the related packages]] page, here are the steps to set up the directory structure and run processCcd:

### Initial directory structure
    mkdir -p rawDownload/A2261
    cd rawDownload/A2261
    wget --content-disposition -i A2261wgetlist    # This will download the compressed fit images
    cd ../..
    
    mkdir input
    echo 'lsst.obs.cfht.MegacamMapper' > input/_mapper    # Declare an instrument mapper for the DM butler

The [butler](https://confluence.slac.stanford.edu/download/attachments/198087681/DM%20Boot%20Camp%20afw%2BButler.pdf?version=1&modificationDate=1446748005000&api=v2) is the DM component interacting with the data files
    
### Set up images in a butler compatible directory structure
     setup pipe_tasks
     ingestImages.py input rawDownload/A2261/*.fz --mode link  # The --mode link will create links instead of copying files

### Create a configuration file for processCcd

The processConfig.py configuration file should be present in the working directory. It contains the list of customized configuration parameters. A working initial list can be created in the following way:

    cat > processConfig.py
     root.calibrate.repair.cosmicray.nCrPixelMax=1000000

     root.calibrate.photocal.fluxField='base_CircularApertureFlux_6_0_flux'
     root.calibrate.photocal.magLimit=22.0
     root.calibrate.photocal.photoCatName="e2v"
     root.calibrate.photocal.applyColorTerms=True
     root.calibrate.photocal.badFlags=['base_PixelFlags_flag_edge', 'base_PixelFlags_flag_interpolated', 'base_PixelFlags_flag_saturated', 'base_PixelFlags_flag_crCenter']

    ^D

### run processCcd.py

The following setup shuld be issued once for all in the current shell:
    setup obs_cfht -k -t your_userid
    setup astrometry_net_data -k -t your_userid

    processCcd.py input --output output --id visit=806305 ccd=12 --configfile processConfig.py

This will process the images corresponding to the ccd #12 of the exposure #806305. The output catalogs will be created in the output directory following a structure compatible with the butler. 

With stack v11_0 and depending on the exposure time a crash is possible in the star selection routine used in the PSF determination. In this case, one should install the meas_algorithm package from the github master branch (see: [[Installing the LSST DM stack and the related packages]])

### Astrometry

Two astrometry solvers are available. By default the LSST stack is using the algorithm developed for HSC. An alternative solver based on astrometry.net can be used by adding the following lines in processConfig.py:
     
     from lsst.meas.astrom.anetAstrometry import ANetAstrometryTask
     root.calibrate.astrometry.retarget(ANetAstrometryTask)
     root.calibrate.astrometry.solver.sipOrder=4     # Degree of the polynomial used for the sip distorsion

In order to solve the Astrometry on Abell 2261, one should download the SDSS DR9 Healpix tiles #176 and 503 (see [[Getting astrometry reference files]])






