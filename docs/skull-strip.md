# Skull stripping all subjects

We now have all the tools to create a script that will create a list of
all the subjects, then for each subject, it will change  to the subject's
`anat` directory and run `bet2`, then change back to the study directory.

Let's create a script to do that: `~/Projects/bin/skull_strip.sh`. In this
script, note we are using the `echo` command to print the command that will
be run rather than actually running it.  This can be a very helpful tool
to check that the rest of the script is working and has no errors.

```
#!/bin/bash

# Load needed modules
module purge
module load fsl/6.0.7.14
module list

# Put our script directory name in a variable
bindir=$HOME/Projects/bin

# Change explictly to the working data directory
workdir=~/scratch/ds000102
cd $workdir

# Get a listing of the directory names that are sub- followed by any
# two numerals
subs=$(ls -d sub-[0-9][0-9])

# Using -e let's us add a blank line with '\n' inside the quotes.
# Print a message to standard out about what we are going to do
# so we can tell we're making progress

echo -e "\nAbout to run bet2 on the following subjects\n"
$bindir/print_sub_list.sh

echo -e "\n#-- Begin skull strip all subjects\n"

# Now we do the real work
# Set a counter variable
count=1
for sub in $subs
do
    cd $sub/anat
    echo "Stripping $sub"
    echo bet2 ${sub}_T1w.nii.gz \
        ${sub}_T1w_brain_f02.nii.gz \
        -f 0.2 -m
    # Increment count ready for next subject
    count=$((count+1))
    cd $workdir
done
echo -e "\n#-- End skull strip of all subjects\n"
```

Let's NOT remove the `echo` just yet, because we want this to run from a
Slurm job, which will be taken up in the next sections.
