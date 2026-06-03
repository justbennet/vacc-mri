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
