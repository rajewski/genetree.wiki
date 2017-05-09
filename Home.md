Welcome to the genetree wiki!

## Introduction
At present this repository includes two scripts: trinity.sh is designed to assemble transcriptomes from PE RNA-seq reads, and trinotate.sh is designed to functionally annotate the assembled transcripts. Currently the trinotate script is still being workout and does not work.

To use these scripts, it is assumed that you have a working knowledge of both RNA-seq methodologies and command line tools. Both are equally important.

## Changing Options in the Script
### Queueing Options
The first lines of the trinity.sh script contain several resource requests that are interpreted when you run the script on the slurm cluster. The bare bones of this script will work on the PBS queueing system, but you will need to change these resource request lines.

    #SBATCH --ntasks=16
This requests a certain number of processors to run this job. This same number needs to be used after the --cpu flag when trinity is called later in the script. More processors will make this run faster, but it will also delay how long until your job is scheduled by the queueing system. Depending on the queue you submit this two, the maximum number of cpus is either 32 or 64

    #SBATCH --nodes=1
This option should be set to 1 unless you plan to parallelize this with MPI. If you don't know what that means, don't change this number.

    #SBATCH --mem=400G
The amount of memory requested should be at least 10G for every cpu you request. If you job fails because of memory, you can increase this to about 20G for every core. When trinity calls butterfly, this is the mot memory intensive part of the job. To avoid memory related problems I have used the --bflyCalculateCPU flag in the trinity command so that butterfly will determine the maximum number of CPUs to use based on this amount of memory. This seems to prevent most of the job failures due to memory.

    #SBATCH --time=06:00:00
This option can be left off and will default to 1 week, however, given the high amount of resources this job is requesting, leaving the time set to the default will delay when the queueing system starts you job. For a typical run to assemble ~33 million reads with 16 CPUs, it takes about 3 hours. I have built in some wiggle room in case we use more reads.

    #SBATCH --mail-user=araje002@ucr.edu
    #SBATCH --mail-type=ALL
Using these two options will send an email to notify you that the job has started, stopped, ended, or been cancelled. You will want to change the email address to your own.
   

