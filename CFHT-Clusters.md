## Datasets

CFHT images can be downloaded from the [cadc portal](http://www2.cadc-ccda.hia-iha.nrc-cnrc.gc.ca/en/search/?collection=CFHT&noexec=true#queryFormTab)

Two sets of images corresponding to Abell 1835 and Abell 2261 are available in [github](https://github.com/DarkEnergyScienceCollaboration/ReprocessingTaskForce/tree/master/datasets/cfht-clusters) 

in order to download them:

    wget --content-disposition -i FILE_NAME 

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







