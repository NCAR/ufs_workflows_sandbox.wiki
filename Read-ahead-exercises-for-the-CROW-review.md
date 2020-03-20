# Prerequisites
To complete these exercises, users must have an account on NOAA's Hera supercomputer. You will also need a project on Hera that you can use to submit small serial jobs to the batch nodes and to write a small amount of information to disk (approximately XMB total). You will not need to run the end-to-end HAFS workflow in these exercises, since CROW is only used during the first job in the workflow.

# Running the existing HAFS configuration system (without CROW)
## Background information
In this exercise, we will be running the HAFS launcher, which is the first job that is run for any HAFS experiment. The role of the launcher is to set up the initial directory structure for the experiment and to produce a file in the com/ directory called storm1.conf that summarizes the entire experiment configuration. The storm1.conf file will be read by the python scripts in the scripts/ directory to implement job-specific settings during subsequent steps in the workflow.

## Logging in
To log onto Hera, type:  
`ssh Firstname.Lastname@hera-rsa.princeton.rdhpcs.noaa.gov`,  
where Firstname.Lastname is your username on Hera.

## Obtaining the code
The code for this exercise has been precompiled on Hera. Regardless of whether CROW is used in HAFS, there is no connection between the HAFS build and the user-specified configuration (e.g., whether or not ocean coupling will be used). Therefore, it is not necessary to go through the process of building the code for the purposes of this review. 

Copy the precompiled code to a directory in which you have write permission. Note: It is likely too large to place in your home/ directory.

If you use the tcsh shell:  
`setenv HOMEhafs /directory/with/write/permission/HAFS_noCROW`  
If you use the bash shell:  
`export HOMEhafs=/directory/with/write/permission/HAFS_noCROW`  

```
cd $HOMEhafs  
cp -rp /scratch1/BMC/dtc-hwrf/Evan.Kalina/HAFS_noCROW .  
cd HAFS_noCROW  
```

## Setting up the experiment
Enter the rocoto directory:  
`cd rocoto`  

Edit the cronjob_hafs_crowreview.sh script to define the experiment by setting:
```
Rocotohafs=$HOMEhafs/rocoto  
YMDH=2019091600  
SID=09L  
CASEROOT=HISTORY  
```  

These settings define the location of the XML ($Homehafs/rocoto), the cycle you wish to run (2019091600), the storm (09L), and that this is a retrospective run (HISTORY). The settings are passed as arguments to the run_hafs.py script, which is in the rocoto/ directory. The run_hafs.py script uses the arguments and the settings in the UNIX-style configuration files in the parm/ directory to populate the template XML in the rocoto/ directory called hafs_workflow.xml.in. It then writes a new XML file, X.xml, that the workflow manager (in this case Rocoto) uses to submit jobs to the batch system to advance the workflow.

Save your work and exit the script.

## Running the HAFS launcher
To run the launcher:  
`./cronjob_hafs_crowreview.sh`  

You will see a number of configuration settings and other output printed to the screen as the run_hafs.py script runs. After this script runs, the launch job is submitted to the batch node. It should only take a minute or less for this job to complete.

## Examine the output
-Launch log  
-storm1.conf, particularly sections like [gsi_d02], defining a namelist for a component.  
-XML, compare template and actual XML