# Creating the job script

Let's now create a job script that actually does something now.

For convenience, we'll call all the commands that you want to run the
**body** of the script, and all the stuff that precedes the body the
**preamble**.

Using the list of job options on the [Defining a job](sbatch.md) page,
you should edit `hello.sh` to have the following contents.

```
#!/bin/bash

#------------ Begin job specification

#SBATCH --job-name="hello"
#SBATCH --partition=general

#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=4gb

# Time format is: dd-hh:mm:ss
#SBATCH --time=10:00

#------------ Begin job

echo "Hello, world"

```

Now that we have a Slurm job script, we submit it with the `sbatch` command.

```
[grundoon@vacc-login Projects]$ sbatch ~/hello.sh
Submitted batch job 4367584
```

The output from `sbatch` is a **JobID**. Unless you say otherwise in the
job script, the output file from the Slurm job will include the JobID and
for the JobID above will be `slurm-4367584.out`.  We can see what is in
the output file using the `cat` command.

```
[grundoon@vacc-login Projects]$ cat slurm-4367584.out 
Hello, world
```

In the next section, we'll create the job script that does skull stripping.

