# Introduction

# Preparations

## SLAC account

SLAC account are individual user accounts. To get a SLAC computing account, there to 

    https://confluence.slac.stanford.edu/display/LSSTDESC/Home

For confluence, ask [confluence-admin@slac.stanford.edu](confluence-admin@slac.stanford.edu). Once the unix account created, it will automatically be used to connect to confluence.

## Connections

- connection between the SLCA poratl and the CC operated by a daemon runing on the VM machin
 
    /home/descprod/Pipeline2/bsub/srs-sub-dev

- connect to the VM from ccage trhough ssh (ccosvms0136)
- no password for the descprod account. From the VM, do:
    
    sudo -u descprod -i

## Tests

Here are an outline of what has currently been done, and should be re-tested.

- script might need to be change to make sure that we don't get an error due to the fact that files already exist. See [http://srs.slac.stanford.edu/Pipeline-II/exp/SRS/log.jsp?pi=41888307](http://srs.slac.stanford.edu/Pipeline-II/exp/SRS/log.jsp?pi=41888307)

- job must be launched from the web interface (login needed): 

    http://srs.slac.stanford.edu/Pipeline-II/exp/LSST-DESC/admin.jsp

or via command line at SLAC (not doc on that yet). 

- scripts to execute must be located under

 /sps/lsst/dev/lsstprod/clusters/workflows/scripts/

- the pipeline launch a stream of the ClustersDM task, defined by the ClustersDM.xml file,. This task contain a process called 'ingest', executing the script BATCH_NAME=ClustersBatch.sh

## Scripts

All scripts are currently saved under workflows/CFHT/clusters

## Twinkles workflows

http://srs.slac.stanford.edu/Pipeline-II/exp/LSST-DESC/task.jsp?task=41814431
 
## Things to clarify

- objectives: deliverable, calendar for the reprocessing campaign, success?
- data: input and output data directories?
- stack: what version of the stack do we want to use?
- other software needed?
- other things to set up at CC-IN2P3?
- who is in charge of the coordination?

# DESC workflow

## Description

https://www.slac.stanford.edu/exp/glast/workbook/sciToolsData/sca_workbook/srs_genericPipeline/2_introduction.html

## Online server

http://srs.slac.stanford.edu/Pipeline-II/exp/LSST-DESC/admin.jsp
