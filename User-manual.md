## Running normal job

To use SLURM , one creates a batch job which is a shell script containing the set of commands to run, plus the resource requirements for the job which are coded as specially formatted shell comments at the top of the script. The batch job script is then submitted to SLURM. A job script can be resubmitted with different parameters (e.g. different sets of data or variables).

A typical submission script, in this case using the hostname command to get the computer name, will look like this:

				 
				#!/bin/bash
				#
				#SBATCH -n 1 # Number of cores
				#SBATCH -N 1 # Ensure that all cores are on one machine
				#SBATCH -t 0-00:05 # Runtime in D-HH:MM
				#SBATCH -p serial_requeue # Partition to submit to
				#SBATCH --mem=100 # Memory pool for all cores (see also --mem-per-cpu)
				#SBATCH -o hostname.out # File to which STDOUT will be written
				#SBATCH -e hostname.err # File to which STDERR will be written
				#SBATCH --mail-type=END # Type of email notification- BEGIN,END,FAIL,ALL
				#SBATCH --mail-user=ajk@123.com # Email to which notifications will be sent
				 
				hostname

The SLURM system copies many environment variables from your current session to the compute host where the script is run including PATH and your current working directory. As a result, you can specify files relative to your current location (e.g. ./project/myfiles/myfile.txt).

**SBATCH -n 1**
This line sets the number of cores that you're requesting. Make sure that your tool can use multiple cores before requesting more than one. If this parameter is omitted, SLURM assumes -n 1.
 

**SBATCH -N 1**
This line requests that the cores are all on node. Only change this to >1 if you know your code uses a message passing protocol like MPI. SLURM makes no assumptions on this parameter -- if you request more than one core (-n > 1) and your forget this parameter, your job may be scheduled across nodes; and unless your job is MPI (multinode) aware, your job will run slowly, as it is oversubscribed on the master node and wasting resources on the other(s).

**SBATCH -t 5**
This line specifies the running time for the job in minutes. You can also the convenient format D-HH:MM. If your job runs longer than the value you specify here, it will be cancelled. NOTE! If this parameter is omitted on any partition, the your job will be given the default of 10 minutes.

**SBATCH -p serial_requeue**
This line specifies the SLURM partition (AKA queue) under which the script will be run. The serial_requeue partition is good for routine jobs that can handle being occasionally stopped and restarted. PENDING times are typically short for this queue. See the partitions description below for more information

**SBATCH --mem=100**
It is better to specify the amount of memory (in MB) that you will be using for your job. Accurate specifications allow jobs to be run with maximum efficiency on the system. There are two main options, --mem-per-cpu and --mem. The --mem option specifies the total memory pool for one or more cores, and is the recommended option to use. If you must do work across multiple compute nodes (e.g. MPI code), then you must use the --mem-per-cpu option, as this will allocate the amount specified for each of the cores you're requested, whether it is on one node or multiple nodes. If this parameter is omitted, the smallest amount is allocated, usually 100 MB. And chances are good that your job will be killed as it will likely go over this amount.

**SBATCH -o hostname.out**
This line specifies the file to which standard out will be appended. If a relative file name is used, it will be relative to your current working directory. If this parameter is omitted, any output will be directed to a file named slurm-JOBID.out in the current directory.

**SBATCH -e hostname.err**
This line specifies the file to which standard error will be appended. SLURM submission and processing errors will also appear in the file. If this parameter is omitted, any output will be directed to a file named slurm-JOBID.out in the current directory.

**SBATCH --mail-type=END**
Because jobs are processed in the "background" and can take some time to run, it is useful send an email message when the job has finished (--mail-type=END). Email can also be sent for other processing stages (START, FAIL) or at all of the times (ALL)

**SBATCH --mail-user=ajk@123.com**
The email address to which the --mail-type messages will be sent.


## Deploying Docker image
## Running containerized job