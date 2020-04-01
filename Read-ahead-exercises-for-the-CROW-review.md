# Exercise one
If you haven't already, please complete the survey on the HWRF and HAFS workflows at this link by **April 20th**: https://forms.gle/AHND619iHdBqrL239

While helpful, you do not need to have HWRF or HAFS experience to complete the survey. A general knowledge of workflows will be sufficient to provide valuable input. The feedback you submit will be used to evaluate whether CROW can fulfill the requirements set forth by the community, and to make other design decisions in HAFS.

# Exercises Two and Three Prerequisites
To complete the next two exercises, users must have an account on NOAA's Hera supercomputer. You will also need a project on Hera that you can use to submit small serial jobs to the batch nodes and to write a small amount of information to disk (approximately XMB total). You will not need to run the end-to-end HAFS workflow in these exercises, since CROW is only used to configure the workflow, which is accomplished by the first job in an end-to-end HAFS run.

# Exercise Two: Running the existing HAFS configuration system (without CROW)
## Background information
In this exercise, we will be running the HAFS launcher, which is the first job that is run for any HAFS experiment. The role of the launcher is to set up the initial directory structure for the experiment, parse the tropical cyclone position, intensity, and size from the "tcvitals" file for use by subsequent jobs, and to produce a file in the com/ directory called storm1.conf that summarizes the entire experiment configuration. The storm1.conf file will be read by the python scripts in the scripts/ directory to implement job-specific settings during subsequent steps in the workflow.

## Logging in
To log onto Hera, type:  
`ssh Firstname.Lastname@hera-rsa.princeton.rdhpcs.noaa.gov`,  
where Firstname.Lastname is your username on Hera.

## Obtaining the code
The code for this exercise has been precompiled on Hera. Regardless of whether CROW is used in HAFS, there is no connection between the HAFS build and the user-specified configuration. For example, setting run_ocean=no in parm/hafs_basic.conf will not change whether the Princeton Ocean Model (POM) is compiled. Therefore, it is not necessary to go through the process of building the code for the purposes of this review. 

Copy the precompiled code to a directory in which you have write permission. It is likely too large to place in your home/ directory, so putting it in your project space on one of the scratch filesystems is best.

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

Edit the cronjob_hafs_crowreview.sh script to define the experiment:
```
Rocotohafs=$HOMEhafs/rocoto  
YMDH=2019091600  
SID=09L  
CASEROOT=HISTORY  
```  

Save your work and exit the script.  

The settings in cronjob_hafs_crowreview.sh define the location of the rocoto directory ($Homehafs/rocoto), the cycle you wish to run (2019091600), the storm (09L), and that this is a retrospective run (HISTORY). The settings are passed as arguments to the run_hafs.py script in the rocoto/ directory. The run_hafs.py script combines the arguments with the settings in the UNIX-style configuration files in the parm/ directory, and uses them to populate the template XML in the rocoto/ directory called hafs_workflow.xml.in. The result will be a new XML file, X.xml, that the workflow manager (in this case Rocoto) uses to submit jobs to the batch system to advance the workflow.

## Running the HAFS launcher
Load the Rocoto workflow manager:
`module load rocoto/1.3.1`  

Run the script:  
`./cronjob_hafs_crowreview.sh`  

You will see a number of configuration settings and other output printed to the screen once the run_hafs.py script is called. After this script runs, the launch job is submitted to the batch node. It should only take a minute or less for this job to complete.

## Examine the output
-Launch log  
-storm1.conf, particularly sections like [gsi_d02], defining a namelist for a component.  
-XML, compare template and actual XML