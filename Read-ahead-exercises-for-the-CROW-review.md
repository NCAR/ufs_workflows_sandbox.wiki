Performing these exercises will help us obtain valuable feedback that will be used to make design decisions for the HAFS workflow (Exercise 1) and will help you become familiar with the existing HAFS launcher (Exercise 2) and the CROW-driven HAFS launcher (Exercise 3) prior to the review.  

# Exercise One
If you haven't already, please complete the survey on the HWRF and HAFS workflows at this link by **April 20th**: https://forms.gle/AHND619iHdBqrL239

While helpful, you do not need to have HWRF or HAFS experience to complete the survey. A general knowledge of workflows will be sufficient to provide valuable input. The feedback you submit will be used to evaluate whether CROW can fulfill the requirements set forth by the community, and to make other design decisions in HAFS.

# Exercises Two and Three Prerequisites
To complete the next two exercises, users must have an account on NOAA's Hera supercomputer. You will also need a project on Hera that you can use to submit small serial jobs to the batch nodes and to write a small amount of data to disk (approximately 15 GB total). You will not need to run the end-to-end HAFS workflow in these exercises, since CROW is only used to configure the workflow, which is accomplished by the first job in an end-to-end HAFS run.

# Exercise Two: Running the existing HAFS configuration system (without CROW)
## Background information
In this exercise, we will be running the HAFS launcher, which is the first job that is run for any HAFS experiment. A flow chart of the current HAFS workflow is shown below (courtesy Bin Liu, IMSG at EMC):

[[images/hafs_workflow_small.png]]

The role of the launcher is to set up the initial directory structure for the experiment, parse the tropical cyclone position, intensity, and size from the "tcvitals" file for use by subsequent jobs, and to produce a file in the com/ directory called storm1.conf that summarizes the entire experiment configuration. The storm1.conf file will be read by the scripts in the scripts/ directory to implement job-specific settings during subsequent steps in the workflow. The launcher also produces an XML file that is used by the Rocoto or ecFlow workflow managers to advance the workflow.

## Logging in
To log onto Hera with a RSA token, type:  
`ssh -Y Firstname.Lastname@hera-rsa.boulder.rdhpcs.noaa.gov`,  
where Firstname.Lastname is your username on Hera. You should enter your four-digit PIN followed by the passcode displayed on your RSA token when prompted.  

If you need to use your CAC to log onto Hera or have any difficulties with using your token to log in, first [consult the instructions at this link](https://rdhpcs-common-docs.rdhpcs.noaa.gov/wiki/index.php/Logging_in). If you still have questions, please email rdhpcs.hera.help@noaa.gov to open a help ticket.  

## Obtaining the code
The code for this exercise has been precompiled on Hera. Regardless of whether CROW is used in HAFS, there is no connection between the HAFS build and the user-specified configuration. For example, setting run_ocean=no in parm/hafs_basic.conf will not change whether the Princeton Ocean Model (POM) is compiled. Therefore, it is not necessary to go through the process of building the code for the purposes of this review. 

Copy the precompiled code to a directory for which you have write permission. It is too large to place in your home/ directory, so you'll need to put it in your project space on one of the scratch filesystems.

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

Open system.conf in a text editor. In the [config] section of the file, set disk_project and cpu_account to a project that you can use to write to disk and to submit jobs to the batch system. You do not need to change the tape project, since we are only running the launcher. If you are unsure of what disk projects you belong to, type "saccount_params" at the command line ([saccount_params documentation](https://rdhpcs-common-docs.rdhpcs.noaa.gov/wiki/index.php/Getting_Information_About_Your_Projects_-_SLURM#Get_Current_Disk_quota.2Fusage.2C_Priority_.28LevelFS.29.2C_30-day_Allocation.2C_and_last_30-day_Usage_information)).

Next, edit the CDNOSCRUB, CDSAVE, and CDSCRUB entries in the [dir] section, and set them to paths that contain your disk project. For example, if the disk project you specified in the [config] section is located in /scratch1/NCEPDEV/, you would modify the paths to read:

```
## Non-scrubbed directory for track files, etc.  Make sure you edit this.
CDNOSCRUB=/scratch1/NCEPDEV/{disk_project}/noscrub/{ENV[USER]}/hafstrak
## Save directory.  Make sure you edit this.
CDSAVE=/scratch1/NCEPDEV/{disk_project}/save/{ENV[USER]}
## Scrubbed directory for large work files.  Make sure you edit this.
CDSCRUB=/scratch1/NCEPDEV/{disk_project}/scrub/{ENV[USER]}
```

For disk projects not under the NCEPDEV/ portfolio, the noscrub/ and scrub/ directories should follow the {ENV[USER]}/ directory in the CDNOSCRUB and CDSCRUB paths, respectively. In addition, you should remove the save/ directory from the CDSAVE path entirely. For example, if you have a disk project under the BMC/ portfolio:

```
## Non-scrubbed directory for track files, etc.  Make sure you edit this.
CDNOSCRUB=/scratch1/BMC/{disk_project}/{ENV[USER]}/noscrub/hafstrak
## Save directory.  Make sure you edit this.
CDSAVE=/scratch1/BMC/{disk_project}/{ENV[USER]}
## Scrubbed directory for large work files.  Make sure you edit this.
CDSCRUB=/scratch1/BMC/{disk_project}/{ENV[USER]}/scrub
```

There are several other *.conf files in the parm/ directory, such as hafs_basic.conf and hafs.conf, which describe detailed aspects of the experiment configuration, but it is not necessary to modify those files in this exercise.

Next, enter the rocoto directory:  
`cd ../rocoto`  

Edit the hafs_crow_review.sh script to define the case that will be run:
``` 
YMDH=2019091600  
STID=09L  
CASE_ROOT=HISTORY 
ROCOTOhafs=/directory/with/write/permission/HAFS_noCROW/rocoto  
```  

The settings in hafs_crow_review.sh define the location of the rocoto directory (/directory/with/write/permission/HAFS_noCROW/rocoto), the cycle you wish to run (2019091600), the storm (09L), and that this is a retrospective run (HISTORY). The settings are passed as arguments to the run_hafs.py script in the rocoto/ directory. The run_hafs.py script combines the arguments with the settings in the UNIX-style configuration files in the parm/ directory, and uses them to populate the template XML in the rocoto/ directory called hafs_workflow.xml.in. The result will be a new XML file, hafs-HAFS_noCROW-09L-2019091600.xml, which the workflow manager (in this case Rocoto) uses to submit jobs to the batch system to advance the workflow.  

Save your work and exit the script.

## Running the HAFS launcher
Load the Rocoto workflow manager:
`module load rocoto/1.3.1`  

Run the script:  
`./hafs_crow_review.sh`  

You will see a number of configuration settings and other output printed to the screen once the run_hafs.py script is called. Some of this output is a result of "sanity checks" that the run_hafs.py script performs to make sure that the directory structure you specified in parm/system.conf is valid and that a "tcvitals" record exists for the storm and cycle that you specified in hafs_crow_review.sh.  

If the script runs successfully, you will see "INFO: Success. Rejoice: hurrah!" reported near the end of the output. You can safely ignore the "cannot find executable" messages that are printed about halfway through the output. These messages are the result of the scripts trying to figure out which MPI implementation is available on the host machine. If the script exits with "CRITICAL:  Sanity check failed," this most likely indicates a problem with the directory structure that you specified in parm/system.conf. Refer to the output message for specific details. You can make changes to parm/system.conf and then attempt to rerun the hafs_crow_review.sh script.  

Once the run_hafs.py script exits successfully, the launch job is submitted to the batch node. It should only take a minute or two for this job to complete. To check the status of your job, type:

`squeue -u Firstname.Lastname`, where Firstname.Lastname is your username on Hera.  

The job will be listed as "PENDING" while it is in the queue, "RUNNING" while it is running, and will disappear from the queue once it completes.

## Examine the output
### Log file output from the launch job
In the CDSCRUB directory that you defined in parm/system.conf, you'll see a tree of subdirectories: HAFS_noCROW/2019091600/09L. Once the launch job starts running, a log file called hafs_launch.log will be written to the 09L subdirectory. Open this file in a text editor.  

A majority of the output consists of the environment settings on the compute node that ran the job, which can be useful for troubleshooting environment problems. In general, the run environment consists of a combination of settings from your startup file (e.g., ~/.cshrc or ~/.bashrc), settings you enter on the command line, environment variables set by the HAFS scripting system (e.g., ush/hafs/launcher.py), and environment variables set by the ush/rocoto_pre_job.sh script that runs before each job in the workflow. The purpose of the rocoto_pre_job.sh script is to establish and maintain a consistent environment through the duration of the workflow execution. It contains logic to auto-detect whether the code is running on a RDHPCS machine like Jet or Hera or a generic Linux machine so that it can enforce some machine-specific settings.

The remainder of the log file contains output from setting up the directory structure and experiment configuration specified in parm/*.conf and from parsing the "tcvitals" file to find the record associated with this cycle of this storm (i.e., 2019091600 09L). The final vitals record for this experiment is written to the tmpvit file in the same directory as hafs_launch.log.

### storm1.conf file

The storm1.conf file is a master configuration file that is written by the launcher to ${CDSCRUB}/HAFS_noCROW/com/2019091600/09L. You can think of the default configuration of the storm1.conf file as a concatenation of four configuration files from the parm/ directory: system.conf, hafs_basic.conf, hafs.conf, and hafs_input.conf. Note that the configuration information in those files can be overwritten by the user by providing additional customized *.conf files or command-line options to run_hafs.py in rocoto/hafs_crow_review.sh before running the launcher. Regardless of whether the user modifies the configuration, the scripts under ush/ read from the storm1.conf file, rather than referring back to the individual configuration files under parm/.

Open the storm1.conf file in a text editor. The file contains settings pertaining to the directory structure, experiment configuration, and even component-level namelists. One example of a component-level namelist is the [forecast] section, which is used by the scripts to prepare the input.nml file that contains the namelist for the UFS atmosphere model.

### Experiment XML file

Return to the rocoto/ directory contained within the HAFS code. Consider the template XML file, hafs_workflow.xml.in. The launcher uses the configuration settings from parm/*.conf and any settings included in hafs_crow_review.sh to replace the variables in hafs_workflow.xml.in with the actual values. The resulting XML file, hafs-HAFS_noCROW-09L-2019091600.xml, is used by rocoto to advance the workflow. It is useful to perform either a simple diff between the template and the final XML or an xxdiff (remember to load the xxdiff module first). Notice, for instance, how the RUN_GSI variable from the template gets replaced with the value from parm/hafs_basic.conf:  

```
-  <!ENTITY RUN_GSI "@[RUN_GSI]">  
+  <!ENTITY RUN_GSI "NO">
```

# Exercise Three: Running the HAFS configuration system with CROW  

In this exercise, we will repeat the previous exercise of setting up and running the HAFS launcher, but this time we will run the CROW-based launcher. In general, the steps to set up the experiment will be the same, but the look and feel of the configuration files will be different, because CROW uses a CROW-specific form of Yet Another Markup Language (YAML) configuration files instead of INI configuration files.  

Start by copying the CROW-driven version of HAFS to a directory in which you have write permission.

```
cd /directory/with/write/permission/  
cp -rp /scratch1/BMC/dtc-hwrf/Evan.Kalina/HAFS_CROW .  
cd HAFS_CROW  
```

In the CROW-driven HAFS, the template for Hera in the parm/ directory is called system.yaml.hera, and it should be copied to a file called system.yaml:  

```
cd parm/  
cp -p system.yaml.hera system.yaml  
```

Next, open system.yaml and set your disk/CPU project and define a directory structure for the experiment for which you have write permission. Notice that the format of this file is markedly different from the previous exercise. It is written in CROW-YAML, rather than INI format. As an example, consider the CDNOSCRUB, CDSAVE, and CDSCRUB entries for a disk project in the NCEPDEV/ portfolio:  

```
CDNOSCRUB: !uexpand "/scratch1/NCEPDEV/{all.disk_project}/noscrub/{tools.env('USER')}/hafstrak"
CDSAVE: !uexpand "/scratch1/NCEPDEV/{all.disk_project}/save/{tools.env('USER')}"
CDSCRUB: !uexpand "/scratch1/NCEPDEV/{all.disk_project}/scrub/{tools.env('USER')}"  
```

The "Key: Value" statements are typical of all YAML configuration files. However, the !uexpand command is unique to the implementation of YAML in CROW. The family of !expand commands performs string expansion. A !uexpand expands the string but does not cache the result in memory. That way, if you change any variables and access the !uexpand again, it will recalculate based on the new values. If you wanted to cache the result in memory, you would use !expand instead of !uexpand.  

Variables without a prefix are taken from the local scope, so "env" will look for an "env" variable in the local scope. The "tools" and "all" are special global variables. The "tools" symbol refers to crow.config.tools.CONFIG_TOOLS. There, the getenv function accesses os.environ and returns the variable. The "all" symbol searches several scopes for a variable, including the "config," "dir," "exe," "cyc," "task," and "more" sections of the YAML configuration files.  

Save your changes to system.yaml and change directories to ../rocoto. Repeat the process of defining the experiment by editing the hafs_crow_review.sh script, which is similar in content to the script in the previous exercise:  

``` 
YMDH=2019091600  
STID=09L  
CASE_ROOT=HISTORY 
ROCOTOhafs=/directory/with/write/permission/HAFS_CROW/rocoto  
```  

Then save the script, load the rocoto module if you haven't already, and run the script:  
```
module load rocoto/1.3.1  
./hafs_crow_review.sh  
```

The same exercises to review the output from the launch job can now be repeated. The storm1.conf file is now called storm1.yaml, and its formatting is more complex due to the use of CROW string expansion (e.g., !uexpand) and other commands. The other outputs are substantially similar.