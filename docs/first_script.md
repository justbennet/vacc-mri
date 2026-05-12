## Shell script example

You wrote your first _shell script_ as the introduction to nano.  A shell
script is simply a file that contains commands as you would type them at
the command line.  Anything you can do from the command line can be done
from a script.

Let's create a more realistic example of a shell script.  To get set up
for this, remove the `~/ds000102` directory you created from the command
line.  The command to remove a directory `rmdir` will only remove a directory
if it is empty.  To remove a directory and its contents, you use the `rm`
command but give it the options to recurse.  When using a recursive remove,
it is always a good idea to give it the full path to what you are removing.

```
$ rm -r ~/ds000102
```

Now, let's create a script to get back what we just removed.  We'll use
nano to create a script called `get_sub-01.sh`.  You can give nano a file
name as an argument.

```
$ nano get_sub-01.sh
```

If the file exists, nano will open it; if it does not, that's the name that
will be used when you exit/save.

Into that file, you should put the following lines, which we'll explain
below.

```
#!/bin/bash

cd ~
mkdir ds000102
cd ds000102
cp -Rp /gpfs1/sw/examples/mri-data/ds000102/sub-01 ./
ls sub-01
ls -l sub-01/anat
ls -l sub-01/func

module purge
module load fsl/6.0.7.14
module list

cd sub-01/anat
bet2 sub-01_T1w.nii.gz \
    sub-01_T1w_brain_f02.nii.gz \
    -f 0.2 -m
```

By now, you should be able to tell what all the commands in the first block
do.  They're the same commands you used from the prompt.

We start the module commands with `purge`, which removes any already loaded
modules to make sure we've got only what we need.

Finally, we get to the real work, which is moving to the subject's anat
directory and running the brain extraction.  Note that it's been
broken onto three lines now.  The `\` at the end of the first two lines
tell the shell that the command will continue on the next line.  There
cannot be ANY characters after the `\`, not even a space.

Exit and save the file.  Now, set the execute permission and run it.

To confirm that it worked, you should

```
$ ls ds000102/sub-01
anat  func

$ ls ds000102/sub-01/anat
sub-01_T1w_brain_f02.nii.gz              sub-01_T1w.nii.gz
sub-01_T1w_brain_f02.nii.gz_mask.nii.gz
```
