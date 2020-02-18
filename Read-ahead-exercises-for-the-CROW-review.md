Instructions for how to perform exercises in advance of the CROW review will appear here.

# Prerequisites
To complete these exercises, users must have an account on NOAA's Hera supercomputer. These exercises involve small serial jobs that can be run on the front-end nodes (we will not be running the full HAFS workflow).

# Running the existing HAFS configuration system (without CROW)
## Obtaining the code
The code for this exercise has been pre-built on Hera. Copy it to a directory in which you have write permission. Note: It is likely too large to place in your home/ directory.

`cd /directory/with/write/permission/`  
`cp -rp /scratch1/BMC/dtc-hwrf/Evan.Kalina/HAFS_noCROW .`
`cd HAFS_noCROW`