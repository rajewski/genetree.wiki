### Queueing Options
The first lines of the trinity.sh script contain several resource requests that are interpreted when you run the script on the slurm cluster. The bare bones of this script will work on the PBS queueing system, but you will need to change these resource request lines.

    #SBATCH --ntasks=16
This requests a certain number of processors to run this job. This same number needs to be used after the `--cpu` flag when trinity is called later in the script. More processors will make this run faster, but it will also delay how long until your job is scheduled by the queueing system. Depending on the queue you submit this two, the maximum number of cpus is either 32 or 64

    #SBATCH --nodes=1
This option should be set to 1 unless you plan to parallelize this with MPI. If you don't know what that means, don't change this number.

    #SBATCH --mem=400G
The amount of memory requested should be at least 10G for every cpu you request. If you job fails because of memory, you can increase this to about 20G for every core. When trinity calls butterfly, this is the mot memory intensive part of the job. To avoid memory related problems I have used the `--bflyCalculateCPU` flag in the trinity command so that butterfly will determine the maximum number of CPUs to use based on this amount of memory. This seems to prevent most of the job failures due to memory.

    #SBATCH --time=06:00:00
This option can be left off and will default to 1 week, however, given the high amount of resources this job is requesting, leaving the time set to the default will delay when the queueing system starts you job. For a typical run to assemble ~66 million paired-end reads with 16 CPUs, it takes about 5 hours. I have built in some wiggle room in case we use more reads.

    #SBATCH --mail-user=araje002@ucr.edu
    #SBATCH --mail-type=ALL
Using these two options will send an email to notify you that the job has started, stopped, ended, or been cancelled. You will want to change the email address to your own.

### Input File Options
The first line of Unix commands in the script,

    cd /rhome/arajewski/shared/genetree/analysis/
moves into the working directory. This can realistically be any directory you want to work it, but I have chosen to keep all of the scripts in a folder called `/analysis/`. As jobs complete, a log file is also created in this directory, I get into the habit of moving the lob files into a directory called `/analysis/history/` after the job is done. Although the script usually works fine, these log files can be very useful to track down a problem if something does go wrong.

Because this directory is also the directory that is synced to github, I avoid putting the actual input/output data files in this directory. I have tried to call trinity and specify a filepath to an input fastq file in another folder but this caused an error that I couldn't trace down. To avoid this error and also keep my input files out of the `/analysis/` directory, the next 3-5 lines create a set of symbolic links (syminks, like shortcuts) to the input data files located elsewhere.

The first line in this block,

    rm -f reads*
removes any symlinks that had been previously created. This is important because creating a new symlink will NOT overwrite an existing one and it will also NOT cause an error bad enough to stop the script from running. This will cause an analysis to be rerun on a previous set of data without telling you.

After the old symlinks are removed, the next lines create symlinks to the new files you want to work with. As it is set up now, this script instructs Trinity to use paired-end data by specifying the `--left` and `--right` flags followed by the filenames of the fastq files. If you are inputting 2 or more sets of paired fastq files, you must separate them by a comma and list them in the same order. For instance, if you write `--left Pair1_left.fastq.gz, Pair2_left.fastq.gz` you CANNOT specify `--right Pair2_right.fastq.gz, Pair1_right.fastq.gz`.

The follow lines of code create 4 symlinks to two pairs of fastq files. For simplicity they are named `reads1.fastq.gz` through `reads4.fastq.gz`. 

    ln -s /rhome/arajewski/shared/genetree/sequencing/flowcell608_lane1_pair1_ACTTGA.fastq.gz reads1.fastq.gz
    ln -s /rhome/arajewski/shared/genetree/sequencing/flowcell608_lane1_pair2_ACTTGA.fastq.gz reads2.fastq.gz
    ln -s /rhome/arajewski/shared/genetree/sequencing/flowcell608_lane1_pair1_GATCAG.fastq.gz reads3.fastq.gz
    ln -s /rhome/arajewski/shared/genetree/sequencing/flowcell608_lane1_pair2_GATCAG.fastq.gz reads4.fastq.gz

You should change the filename and file path following the `-s` flag to point to the data files you wish to use. If you are only using one pair of fastq files, you can simply delete the third and fourth lines of this block. Also note that this assumes you are using compressed fastq files (`.fastq.gz`), although I think this is the best option, you can use uncompressed files, but you should modify the file extension of your links to remove the `.gz` suffix.

### Module Loading

The next block of code loads (and unloads) several modules that are necessary to run Trinity.

Because much of Trinity is written in Perl scripts, we need to make sure that our version of Perl corresponds to the version used to write Trinity. The default Perl version on the cluster currently is 5.20.2 is old. The first two lines in this block remove the old version of Perl and replace it with the current (correct) version.

    module unload perl
    module load perl/5.22.0
    module load trinity-rnaseq

### Running Trinity
The next and final command calls and runs the actual Trinity program. 

    Trinity --seqType fq --max_memory 400G --bflyCalculateCPU --left reads1.fastq.gz,reads3.fastq.gz --right reads2.fastq.gz,reads4.fastq.gz --trimmomatic --SS_lib_type RF --CPU 16 --full_cleanup --output /rhome/arajewski/shared/genetree/trinity_output_cestrumdiurnum

This command is accompanied by several flags. Several of these have been discussed above, but I will provide an overview of the ones used here again for clarity. There are many more flags that can be read by Trinity. To find these flags simply load the trinity module and then type `Trinity --show_full_usage_info`.

`--seqType` is a flag used to describe the input data. In this case, we specify that is is `fq` (as opposed to `fa`) meaning that our input data has quality scores embedded in it.

`--max_memory` specifies the maximum amount of RAM the program is allowed to use. This should correspond the the amount of RAM you requesting with the `#SBATCH --mem=400G` option at the beginning of the script.

`--bflyCalculateCPU` was mentioned previously and instructs butterfly (a subprogram of Trinity) not to necessarily use the maximum number of CPUs available, but rather to calculate the number of CPU to use based on the amount of RAM it is allocated. Butterfly is very memory-hungry and can crash if each CPU does not have enough memory.

`--left` and `--right` are followed by the names of the input files to be used for this assembly. As mentioned in the symlink creation section, if multiple pairs of input files are used, they should be listed in the same order after the `--left` and `--right` flags, respectively. As it is written this script is using 2 pairs of input files. If you are using fewer (or more) pairs, you should delete (or add) the corresponding symlinks above and also remove (or add) the symlink names after the `--left` and `--right` flags.

`--trimmomatic` is used here to remove the low quality based from our reads. Trimmomatic has a number of other settings that can be tweaked, but here we are using the defaults. This option makes sure that only high quality base calls are used for the assembly.

`--SS_lib_type` is a slightly more complicated option that is only used if your RNA-seq library prep is strand specific. This option specifies which set of reads is the forward and which is the reverse. In the case of an NEB Ultra Strand Specific kit, `RF` is the correct input for this.

`--CPU` corresponds to the number of processors to use and this should match what was specified in the `#SBATCH --ntasks=16` at the beginning of the script.

`--full_cleanup` is used to to instruct Trinity to remove all of the intermediate output files that are created. With this option, trinity will only create a `Trinity.fasta` file of all of the transcripts.

`--output` is used to specify the output directory for the files. The intermediate files will be created in this directory, but if the `--full_cleanup` option is used the directory will be appended to the `Trinity.fasta` output file. 