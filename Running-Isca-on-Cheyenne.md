These instructions worked as of spring 2023 on the Cheyenne supercomputer. Special thanks to CISL for getting the conda environment set up right to run this! 


A note about copy-pasting from this document to the terminal: if there are quotes, it almost never copies them correctly, so the commands won’t work. 


1. Get yourself a copy of Isca on github:

> Main Isca repo:
> https://github.com/ExeClim/Isca 

> Includes the standard installation instructions (scroll down to where the ReadMe.md is displayed)


> Marysa’s Isca repo:
> https://github.com/marysa 
> If you want to be doing any weird shenanigans with soil moisture, like forcing land to look like a swamp or a desert all the time, clone my repo, as I've modified the source code and added some namelist options to get the bucket model to do this if asked. If you just want standard ExeClim Isca but want it to run on Cheyenne, clone from their repo and just do the cheyenne-specific modifications (especially with regard to the conda environment) further down in the instructions on this page. 

2. Clone from here to get code that is already modified to provide more complete surface energy fluxes and flags to force the land to look like a desert/swamp. 


3. Fork one of these repos to your own github account


4. Log onto Cheyenne and decide where you’d like to store your Isca code. I suggest either “home” or “work”. Home is backed up, Work is not. Mine is in “work” because my home drive is perpetually almost full…

> `ssh -Y cheyenne.ucar.edu`
> `cd /glade/work/$user`



5. Install your own copy of Conda onto Cheyenne or make sure you can access the cisl-provied version; Isca uses conda environments. 
> https://arc.ucar.edu/knowledge_base/83853599 


6. Make a folder in which to store your Isca shenanigans

> `mkdir ISCA`


7. Clone your copy of Isca from github onto Cheyenne (replace this with the copy you forked to your git repo)

> `git clone https://github.com/marysa/Isca.git `

> (will ask for your git user info if you don’t have this set up on Cheyenne)


8. Navigate to your new copy of Isca:

> `cd Isca`


**Here we’re going to deviate from the ExeClim instructions on installing Isca.** 

9. If you forked from Marysa’s repo, the yml file you need is already there (copy the command below and it should work). If you didn’t fork from Marysa’s repo, go grab this file (https://github.com/marysa/Isca/blob/master/conda_environments/isca_env_cisl.yml ), plunk it somewhere on Cheyenne (in your Isca folder would be sensible, but not technically necessary), then run the below command with the path modified to wherever you put the yml file).

10. Rather than creating an environment from the ci/environment-py3.9.yml file, create the environment from the following:

> `conda env create -f conda_environments/isca_env_cisl.yml`

> Note: this might take several minutes. 


11. Now activate the environment that you just created by typing:

> `conda activate isca_env_cisl`


12. Now you need to actually install the model. All we’ve done so far is downloaded the code. We’re back to the regular ExeClim installation instructions now (their #4)

> `cd src/extra/python/`
> `pip install -e .`


13. Now you have to add a bunch of stuff to your .bashrc (or in my case .tcshrc) file in your home folder that will tell Isca where to find various bits of itself. If you’re using the bash shell… follow the instructions from ExeClim under “Compiling for the first time”. If you’re using tcsh (which I am on Cheyenne), add the following to the end of your ~/.tcshrc file:

> `vi ~/.tcshrc`

14. Paste this: 

> `# directory of the Isca source code`

> `setenv GFDL_BASE /glade/work/mlague/ISCA/Isca`

> `# "environment" configuration for emps-gv4`

> `setenv GFDL_ENV cheyenne`

> `# temporary working directory used in running the model`

> `setenv GFDL_WORK /gpfs/fs1/scratch/mlague/Isca/rundir`

> `# directory for storing model output`

> `setenv GFDL_DATA /gpfs/fs1/scratch/mlague/Isca/output`

> `setenv GFDL_SOC /ggpfs/fs1/scratch/mlague/Isca/`



15. At this point you need to either “source” your .bashrc or ./tcshrc file 

> `source ~.tcshrc`

> Or log off of cheyenne and log back on which will force it to source. In theory “source” should work but for some reason I have trouble with it on cheyenne. Logging off then on always works. 


16. You should also create the directories that we are pointing to in the .basrch or .tcshrc file, i.e.

> `mkdir  /gpfs/fs1/scratch/$user/Isca`

> `mkdir  /gpfs/fs1/scratch/$user/Isca/rundir`

> `mkdir  /gpfs/fs1/scratch/$user/Isca/output`

> (these directories might have been made automatically but I don’t think they were, and I don’t remember at this point. If they already exist it won’t let you create them.) 


17. At this point, you should be able to run the model. Normally running on Cheyenne you would submit the model to run in the queue with a fancy script that handles resubmitting, number of nodes it should run on, etc. Making those submission scripts is … not something I am good at, and Isca runs so fast that I have thus far avoided bothering to do this by using the “qcmd” command that CISL provides as a quick and dirty way to chuck something in the queue that you don’t want running on a login node. To make sure the model is working, you can START the run on the login node, but don’t run it for long here. For example, to run the “realistic” example, do the following:

> `cd /glade/work/$user/ISCA/Isca/exp/test_cases/realistic_continents`

> `conda activate isca_env_cisl `

> (if you logged off then back on, you need to relaunch the isca conda environment) 

18. Running big things on the login node is considered Very Bad Form and actually CISL has a built in catch that if you use too much memory on a login node it’ll just automatically log you off and you’ll get an automatic passive aggressive email telling you off. So, to avoid both running on the login node AND making a fancy script to deal with the cheyenne queuing system, you can instead do the following:

> `qcmd -- python realistic_continents_variable_qflux_test_case.py &`

19. This will be *like* running on the login node as far as configuration goes, but actually request time and use the queuing system so you don’t fill the login node’s memory. This is NOT frowned upon from a memory point of view. A software engineer would tell you to figure out how to make the proper submission script. Fair enough; I’ve have trouble getting the conda environment to activate using the proper queuing system. So for now, it works. 

> However running with qcmd typically requires an account number to “charge” core-hours to. If qcmd doesn’t work for you (an error along the lines of “specific project number”), you can try and run Isca right from the login node just to see if you can get it working, as follows:

> `python  realistic_continents_variable_qflux_test_case.py`

> (cancel the run with ctrl c) 

> You might get booted off the login node for using too much memory, but Isca is fairly “light” and I suspect you’d be able to get it to compile and to run a few time steps, maybe even several months/years before getting logged off. Don’t do this often, but for the purposes of seeing if you can get the model to run, don’t worry about it too much. DO NOT RUN ON THE LOGIN NODE FOR ACTUAL PRODUCTION RUNS. Figure out how to make a submission script or use the `qcmd` command above.  


> The model should … start to run. A bunch of output will show up on the screen, starting with “waiting for job” (waiting in the queue). But eventually some actual Isca spouting will start printing out. This can take a while, especially if the model hasn’t compiled in a while (or ever). 

> A bunch of “garbage” (stuff you shouldn’t worry about) is going to print as the model actually compiles the fortran code. Things get interesting when the  compiling is done and it actually starts to run. You’ll see this as output along the lines of: 

> `2023-02-16 15:47:57,320 - isca - DEBUG - Integration completed through    1 Jan  2   0: 0: 0`

> `2023-02-16 15:48:03,562 - isca - DEBUG - Integration completed through    1 Jan  3   0: 0: 0`

> `2023-02-16 15:48:09,814 - isca - DEBUG - Integration completed through    1 Jan  4   0: 0: 0`


> At this point, you’ll be able to go check on your model run (easier if you do this in a new tab) at:

> `/gpfs/fs1/scratch/$user/Isca/rundir/experiment/realistic_continents_qflux_test_experiment/run`

> After the model has integrated for a full month, you’ll start to see output saved at:

> `/gpfs/fs1/scratch/$user/Isca/output/realistic_continents_qflux_test_experiment`

> Specifically, the output of the first month of the run is in the following netcdf file:

> `/gpfs/fs1/scratch/$user/Isca/output/realistic_continents_qflux_test_experiment/run0001/atmos_monthly.nc`


**Congratulations, you’ve run Isca! **






20. Okay but you probably want to know how to stop it / run it for a specified length on time. Kill the currently running instantiation with the following:

> `qstat -u $user`

> This will list the jobs you currently have running. Probably you’ve just got the one - grab its number like the following:

>` 8604087.chadmi* mlague   regular  qcmd        42290   1  36    --  01:00 R 00:16`

21. Then kill it with:

> `qdel 8604087`


22. Navigate back to where you were running the model, i.e.

> `cd /glade/work/mlague/ISCA/Isca/exp/test_cases/realistic_continents` 


23. Open realistic_continents_variable_qflux_test_case.py with “less” or your favourite text editor

> `vi realistic_continents_variable_qflux_test_case.py`


24. At the end of the file is the following, which tells it how many months you want the model to run. If you kill a run, it’ll pick up at its last restart file until it has completed this many months (in this case, 121)

> `#Lets do a run!`

> `if __name__=="__main__":`

> `exp.run(1, use_restart=False, num_cores=NCORES)`

> `for i in range(2,121):`

> `exp.run(i, num_cores=NCORES)`


> If you want to change the length of the run, change the “121” in the above. 121 = 10 years x 12 months / year (plus 1, because python indexing = it will stop when it gets to 121, not after it has completed 121). 


>Various places inside this file are where you ask for specific variables to be saved to the output, specify what physics you want the model to run, and critically for you, specify things like what file it should use for the land mask (and in this particular example also for the qfluxes), properties of the land surface and mixed layer, and co2 values. (This example is kind of boring, so most of the stuff you COULD change isn’t actually even listed here. We can talk more about this when you figure out what you want your runs to look like, and you can poke around the other examples). 


25. When you’re doing a reasonably long run, ask for more time in the qcmd command as follows:

> `qcmd -l walltime=12:00:00 -- python realistic_continents_variable_qflux_test_case.py &`


> If it doesn’t complete the whole run in 12 hours, you’ll have to manually go back and submit it again (hence why it would be more elegant to write a shell script to handle this for you. One day. Maybe. Isca runs fast enough I’ve never bothered. Marc (now retired UW atmos software guru) wrote me a script for Olympus that did this. I’d never run CESM like this.)









