When you create a job file (remember, with the .sh extension) the first line of the text file should be:

`#!/bin/bash`

This line is followed by multiple #SBATCH header lines, which contain important information and the characteristics of your job. Below is a description of the most used #SBATCH flags, but you can check out the UTM HPC Cluster website too (https://wiki.utm.utoronto.ca/pages/viewpage.action?pageId=22183950).

`#SBATCH --partition=generalq`  -> you will always want to include this line in the Calculon cluster, to specify the partition to use (it is always equal to 'general').

`#SBATCH --time=1-12:30:00`  -> this flag is for the time you will allow the job to run for. In this case I am choosing to run it for a maximum of 1 day, 12 hours and 30 minutes. If it is less than 24 hours, you can also just type: 23:59:00. The maximum time for a job is 5 days.

`#SBATCH --job-name=myjob`  -> this is the name that will appear when checking the queuing or time run/left for your job (i.e. with the `squeue` command).

`#SBATCH --mail-user=address@utoronto.ca`  -> you will receive updates about your job at this email address (when it starts and when it finishes or exits due to error).

`#SBATCH --mail-type=ALL`  -> recommended to receive all types of notifications about your job.

`#SBATCH --ntasks=2`  -> number of processes used in this job.

`#SBATCH --mem=2G`  -> memory in Gb for the job (check out the UTM HPC website for more details about allocating memory!).

`#SBATCH --output=/scratch/utorid/myjob.out`  -> the path and name of file where the log output of your job will be stored. You can trace here the output that would otherwise be seen in the terminal screen.

`#SBATCH --error=/scratch/utorid/myjob.err`  -> the path and name of file where the error output of your job will be stored (should be empty if there were no errors!).

`#SBATCH --array=1-22`  -> this is optional, only if you are using an array job. This is very useful to run jobs in parallel for several files that only change by a character or number. This is very helpful if you have one file per chromosome and want to run the same program/command for all chromosomes. You will replace the number in your file by a new variable named `$SLURM_ARRAY_TASK_ID`, which in this case will assign numbers from 1 until 22. You can check out the scripts for running SNPTEST, if interested.

**Important:**

If you have questions about your script or anything related to run jobs, you can always submit a ticket through the UTM IT service and they will help you out!