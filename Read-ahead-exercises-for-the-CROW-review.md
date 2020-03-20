Instructions for how to perform exercises in advance of the CROW review will appear here.

# Prerequisites
To complete these exercises, users must have an account on NOAA's Hera supercomputer. These exercises involve small serial jobs that can be run on the front-end nodes (we will not be running the full HAFS workflow).

# Running the existing HAFS configuration system (without CROW)
## Background information
In this exercise, we will be running the HAFS launcher, which is the first job that is run for any HAFS experiment. The role of the launcher is to set up the initial directory structure for the experiment, ingest the template XML file and populate it with settings from the UNIX-style configuration files in the parm/ directory, and produce a summary file in the com/ directory called storm1.conf that summarizes the entire experiment configuration. The XML file produced by the launcher will be used by a workflow manager (in this case Rocoto) to drive the experiment forward by submitting subsequent jobs to the batch system. The storm1.conf file in the com/ directory will be referred to by the python scripts in the scripts/ directory during subsequent jobs.
## Obtaining the code
The code for this exercise has been pre-built on Hera. Copy it to a directory in which you have write permission. Note: It is likely too large to place in your home/ directory.

`cd /directory/with/write/permission/`  
`cp -rp /scratch1/BMC/dtc-hwrf/Evan.Kalina/HAFS_noCROW .` 
`cd HAFS_noCROW` 
## Running the HAFS launcher
