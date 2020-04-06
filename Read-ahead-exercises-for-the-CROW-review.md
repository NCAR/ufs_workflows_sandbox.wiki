Performing these exercises will help us obtain valuable feedback on the design of the HAFS workflow (Exercise 1) and will help you become familiar with the existing HAFS launcher (Exercise 2) and the CROW-driven HAFS launcher (Exercise 3) prior to the review.  

# Exercise One
If you haven't already, please complete the survey on the HWRF and HAFS workflows at this link by **April 20th**: https://forms.gle/AHND619iHdBqrL239

While helpful, you do not need to have HWRF or HAFS experience to complete the survey. A general knowledge of workflows will be sufficient to provide valuable input. The feedback you submit will be used to evaluate whether CROW can fulfill the requirements set forth by the community, and to make other design decisions in HAFS.

# Exercises Two and Three Prerequisites
To complete the next two exercises, users must have an account on NOAA's Hera supercomputer. You will also need a project on Hera that you can use to submit small serial jobs to the batch nodes and to write a small amount of information to disk (approximately XMB total). You will not need to run the end-to-end HAFS workflow in these exercises, since CROW is only used to configure the workflow, which is accomplished by the first job in an end-to-end HAFS run.

# Exercise Two: Running the existing HAFS configuration system (without CROW)
## Background information
In this exercise, we will be running the HAFS launcher, which is the first job that is run for any HAFS experiment. The role of the launcher is to set up the initial directory structure for the experiment, parse the tropical cyclone position, intensity, and size from the "tcvitals" file for use by subsequent jobs, and to produce a file in the com/ directory called storm1.conf that summarizes the entire experiment configuration. The storm1.conf file will be read by the python scripts in the scripts/ directory to implement job-specific settings during subsequent steps in the workflow. The launcher also outputs a file called holdvars.conf that is used by the ecFlow workflow manager in operations, but is not used by Rocoto.

## Logging in
To log onto Hera, type:  
`ssh Firstname.Lastname@hera-rsa.princeton.rdhpcs.noaa.gov`,  
where Firstname.Lastname is your username on Hera.

## Obtaining the code
The code for this exercise has been precompiled on Hera. Regardless of whether CROW is used in HAFS, there is no connection between the HAFS build and the user-specified configuration. For example, setting run_ocean=no in parm/hafs_basic.conf will not change whether the Princeton Ocean Model (POM) is compiled. Therefore, it is not necessary to go through the process of building the code for the purposes of this review. 

Copy the precompiled code to a directory in which you have write permission. It is likely too large to place in your home/ directory, so putting it in your project space on one of the scratch filesystems is best.

```
cd /directory/with/write/permission/  
cp -rp /scratch1/BMC/dtc-hwrf/Evan.Kalina/HAFS_noCROW .  
cd HAFS_noCROW  
```

## Setting up the experiment
First, enter the parm directory:  
`cd parm`  

Copy the Hera system configuration file template to a file called system.conf, which will be read by the HAFS launcher to define the properties of the system that HAFS is being run on and its directory structure:  
`cp -p system.conf.hera system.conf`

Open system.conf in a text editor. In the [config] section of the file, set disk_project and cpu_account to a project that you can use to write to disk and to submit jobs to the batch system. You do not need to change the tape project, since we are only running the launcher.

Next, edit the CDNOSCRUB, CDSAVE, and CDSCRUB entries in the [dir] section, and set them to paths that contain your disk project. For example, if the disk project you specified in the [config] section is located in /scratch1/NCEPDEV/, you would modify the paths to read:

```
## Non-scrubbed directory for track files, etc.  Make sure you edit this.
CDNOSCRUB=/scratch1/NCEPDEV/{disk_project}/noscrub/{ENV[USER]}/hafstrak
## Save directory.  Make sure you edit this.
CDSAVE=/scratch1/NCEPDEV/{disk_project}/save/{ENV[USER]}
## Scrubbed directory for large work files.  Make sure you edit this.
CDSCRUB=/scratch1/NCEPDEV/{disk_project}/scrub/{ENV[USER]}
```

For disk projects not under the NCEPDEV/ portfolio, the noscrub/ and scrub/ directories should follow the {ENV[USER]} directory in the CDNOSCRUB and CDSCRUB paths, respectively. In addition, you should remove the save/ directory from the CDSAVE path entirely.

There are several other *.conf files in the parm/ directory that describe detailed aspects of the experiment configuration, such as hafs_basic.conf and hafs.conf, but it is not necessary to modify those files in this exercise.

Next, enter the rocoto directory:  
`cd ../rocoto`  

Edit the hafs_crow_review.sh script to define the case that will be run:
``` 
YMDH=2019091600  
STID=09L  
CASE_ROOT=HISTORY 
ROCOTOhafs=/directory/with/write/permission/HAFS_noCROW/rocoto  
```  

Save your work and exit the script.  

The settings in hafs_crow_review.sh define the location of the rocoto directory (/directory/with/write/permission/HAFS_noCROW/rocoto), the cycle you wish to run (2019091600), the storm (09L), and that this is a retrospective run (HISTORY). The settings are passed as arguments to the run_hafs.py script in the rocoto/ directory. The run_hafs.py script combines the arguments with the settings in the UNIX-style configuration files in the parm/ directory, and uses them to populate the template XML in the rocoto/ directory called hafs_workflow.xml.in. The result will be a new XML file, hafs-HAFS_noCROW-09L-2019091600.xml, which the workflow manager (in this case Rocoto) uses to submit jobs to the batch system to advance the workflow.

## Running the HAFS launcher
Load the Rocoto workflow manager:
`module load rocoto/1.3.1`  

Run the script:  
`./hafs_crow_review.sh`  

You will see a number of configuration settings and other output printed to the screen once the run_hafs.py script is called. Some of this output is a result of "sanity checks" that the run_hafs.py script performs to make sure that the directory structure you specified in parm/system.conf is valid and that a "tcvitals" record exists for the storm and cycle that you specified in hafs_crow_review.sh. After the run_hafs.py script exits, the launch job is submitted to the batch node. It should only take a minute or less for this job to complete.

## Examine the output
-Launch log  
-storm1.conf, particularly sections like [gsi_d02], defining a namelist for a component.  
-XML, compare template and actual XML

# Exercise Three: Running the HAFS configuration system with CROW
## Background Information
In this exercise, we will repeat the previous exercise of setting up and running the HAFS launcher, but this time we will run the CROW-based launcher. In general, the steps to set up the experiment will be the same, but the look and feel of the configuration files will be different, because CROW uses a CROW-specific form of Yet Another Markup Language (YAML) configuration files instead of INI configuration files.  

Start by copying the CROW-driven version of HAFS to a directory in which you have write permission.

```
cd /directory/with/write/permission/  
cp -rp /scratch1/BMC/dtc-hwrf/Evan.Kalina/HAFS_CROW .  
cd HAFS_CROW  
```

Now, similar to the previous exercise, enter the parm/ directory and copy the system configuration template to a new file. In the CROW-driven HAFS, the template for Hera is called system.yaml.hera, and it should be copied to a file called system.yaml.  

Next, open system.yaml and set your disk/CPU project and define a directory structure for the experiment for which you have write permission. Notice that the format of this file is markedly different from the previous exercise. It is written in CROW-YAML, rather than INI format. As an example, consider the CDNOSCRUB entry:  

```
CDNOSCRUB: !uexpand "/scratch1/NCEPDEV/{all.disk_project}/noscrub/{tools.env('USER')}/hafstrak"   
```

The "Key: Value" statement is typical of all YAML configuration files. However, the !uexpand command is unique to the implementation of YAML in CROW. The family of !expand commands performs string expansion. A !uexpand expands the string but does not cache the result. That way, if you change any variables and access the !uexpand again, it will recalculate based on the new values.  

Variables without a prefix are taken from the local scope, so "env" will look for an "env" variable in the local scope. The "tools" and "all" are special global variables. The "tools" symbol refers to crow.config.tools.CONFIG_TOOLS. There, the getenv function accesses os.environ and returns the variable. The "all" symbol searches several scopes for a variable, including the "config," "dir," "exe," "cyc," "task," and "more" sections of the YAML configuration files.  

Save your changes to system.yaml and change directories to ../rocoto. Repeat the process of defining the experiment by editing the hafs_crow_review.sh script, which is similar in format to the script in the previous exercise. Then save the script and run it.  