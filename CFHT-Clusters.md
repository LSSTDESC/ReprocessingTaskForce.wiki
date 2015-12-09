## Datasets

CFHT images can be downloaded from the [cadc portal](http://www2.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/search/?collection=CFHT&noexec=true#queryFormTab)

Some download configuration files are available on [github](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/tree/master/datasets/cfht-clusters)

in order to download the data :

    wget --content-disposition -i FILE_NAME 

|Cluster          | Ra      | Dec      | Filters | download file |
|-----------------|---------|----------|---------|---------------|
|A1835            |14:01:02 |+02:48:44 |g,r      |[download](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/blob/master/datasets/cfht-clusters/A1835wgetlist)
|A2261            |17:22:28 |+32:06:32 |g,r      |[download](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/blob/master/datasets/cfht-clusters/A2261wgetlist)
|MACSJ2243.3-0935 |22:43:21 |-09:35:43 |u,g,r,i,z|[download](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/blob/master/datasets/cfht-clusters/MACSJ2243.3-0935wget.list)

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
|806414 | 2 |g.MP9401 |
|806415 | 2 |g.MP9401 |
|806416 | 2 |r.MP9601 |
|806417 | 2 |r.MP9601 |
|806418 | 2 |r.MP9601 |
|806419 | 2 |r.MP9601 |

## Image reduction 

The fist step of the image reduction in DM stack is the `processCcd` command line task. Assuming that the stack is installed according to the [[Installing the LSST DM stack and the related packages]] page, here are the steps to set up the directory structure and run `processCcd`:

### Initial directory structure
    mkdir -p rawDownload/A2261
    cd rawDownload/A2261
    wget --content-disposition -i A2261wgetlist    # This will download the compressed fit images
    cd ../..
    
    mkdir input
    echo 'lsst.obs.cfht.MegacamMapper' > input/_mapper    # Declare an instrument mapper for the DM butler

The [butler](https://confluence.slac.stanford.edu/download/attachments/198087681/DM%20Boot%20Camp%20afw%2BButler.pdf?version=1&modificationDate=1446748005000&api=v2) is the DM component interacting with the data files.
    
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

The following setup should be issued once for all in the current shell:

    setup obs_cfht -k -t your_userid
    setup astrometry_net_data -k -t your_userid

Then, processing is performed as follows:

    processCcd.py input --output output --id visit=806305 ccd=12 --configfile processConfig.py

In this example, the script will process the images corresponding to CCD #12 of exposure #806305. The output catalogs will be created in the output directory following a structure compatible with the butler. 

With stack `v11_0` and depending on the exposure time, a crash is possible in the star selection routine used in the PSF determination. In this case, one should install the meas_algorithm package from the github master branch (see: [[Installing the LSST DM stack and the related packages]])

In order to process several images in a single command, one can create a file containing the list of images as the following:

    cat AB2261_good_r.list
    --id visit=806305 ccd=0..35
    --id visit=806306 ccd=0..35
    --id visit=806307 ccd=0..35
    --id visit=806308 ccd=0..35
    --id visit=806416 ccd=0..35
    --id visit=806417 ccd=0..35
    --id visit=806418 ccd=0..35
    --id visit=806419 ccd=0..35

Then the command will be: 

     processCcd.py input --output output @AB2261_good_r.list --configfile processConfig.py  --clobber-config -j 4

the parameter `-j 4` indicates that the task is going to use 4 processors (1 CCD / processor)

### Astrometry

Two astrometry solvers are available. By default the LSST stack is using the algorithm developed for HSC. An alternative solver based on astrometry.net can be used by adding the following lines in processConfig.py:
     
     from lsst.meas.astrom.anetAstrometry import ANetAstrometryTask
     root.calibrate.astrometry.retarget(ANetAstrometryTask)
     root.calibrate.astrometry.solver.sipOrder=4     # Degree of the polynomial used for the sip distortion

In order to solve the Astrometry on Abell 2261, one should download the SDSS DR9 Healpix tiles #176 and 503 (see [[Getting astrometry reference files]])

## Coaddition

Coadding images requires several steps:

### Create a skymap

The first thing is to determine the boundary in sidereal coordinates of the region of interest. For AB2261 this is : 260.8103, 32.2744, 260.9368, 32.5138. ==> Warning : this is only the central part of the ROI

We create a configuration file:

    cat > makeSkyMapConfig.py
    config.skyMap = "discrete"
    config.skyMap["discrete"].projection='TAN'
    config.skyMap["discrete"].raList = [260.8103, 260.9368]
    config.skyMap["discrete"].decList = [32.2744, 32.5138]
    config.skyMap["discrete"].radiusList = [0.0, 0.0]
    config.skyMap["discrete"].pixelScale = 0.185
    config.skyMap["discrete"].patchBorder = 100
    config.skyMap["discrete"].tractOverlap = 1.0
    config.skyMap["discrete"].patchInnerDimensions=[4000, 4000]
    ^D

There are several possible mapping scheme and projection. This one looks reasonable.

For some obscure reason we need to create the following link:

    cd output/calexp
    ln -s .. _parent
    cd ../.. 

then we run makeSkyMap:

    makeSkyMap.py output/calexp --configfile makeSkyMapConfig.py --output output/coadd_dir

Each tile in the skyMap is identified by a tract and a patch number

### Identify the list of tract, patch overlaping the region of interest

    reportPatches.py output/coadd_dir --config raDecRange="260.8103, 32.27445, 260.9367, 32.5138" --id tract=0 patch=0,0 filter=r > patches.txt

the `--id tract=0 patch=0,0` is meaningless but mandatory (this will probably be improved in the future)

Then we need to modify a little bit the `patches.txt` file:
    
     sed -e 's/^/--id filter=r /' patches.txt > patches_r.txt

### Warp images to adjust them to the sky map patches

    We create a file `AB2261_good_r.list` containing the following:

    --selectId filter=r  visit=806305 
    --selectId filter=r  visit=806306 
    --selectId filter=r  visit=806307
    --selectId filter=r  visit=806308 
    --selectId filter=r  visit=806416
    --selectId filter=r  visit=806417
    --selectId filter=r  visit=806418 
    --selectId filter=r  visit=806419 

and run the `makeCoaddTemExp` task:

    makeCoaddTempExp.py output/calexp --output output/coadd_dir --id filter=r @patches_r.txt @AB2261_coadd_good_r.list -j 4

This will create one warped image for each visit/CCD contributing to a each given patch/tract.

One may have to add the option `--timeout 9999999` when running in multiprocessor mode (`-j`) in order to avoid a timeout error.


### Assembling the coadded images

    assembleCoadd.py output/coadd_dir @patches_r.txt @AB2261_coadd_good_r.list

In order to work, `assembleCoadd` needs a special entry in `MegacamMapper.paf` (DM-4430) and a recent version of `pipe_tasks` (post DM-4305).

The following image corresponds to tract=0, patch=5,4:

![patch 5,4](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/blob/master/doc/images/AB2261_coadd_r_5_4_example.png)

Comparison of a galaxy found in tract=1, patch=4,4:
![](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/blob/master/doc/images/sample_galaxy_cfht_4_4.png)

to the same in SDSS:

![](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/blob/master/doc/images/sample_galaxy_sdss_4_4.png)