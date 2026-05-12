# Basic shell commands and MRI data

Some sample data from a study that used the flanker task has been copied
to a directory on the VACC so you do not have to download it from it's
network source, which can be confusing.

The directory in which it has been placed is

```
/gpfs1/sw/examples/mri-data/ds000102
```

We will use this data to demonstrate commands that can be used from the
bash shell prompt.

So as not to belabor things, you can go to the chapter in
[Andy's Brain Book](https://andysbrainbook.readthedocs.io/en/latest/) about
[Navigating the directory tree](https://andysbrainbook.readthedocs.io/en/latest/unix/Unix_01_Navigation.html)
for an explanation of the Linux directory structure.  There are additional
chapters there explaining commands and variables, so use that as a reference.

Here, we'll skip a lot of that explanation and go right to setting up a test
subject's data so you have something work with.

## Looking at the sample data

To find out what your current directory is, you use the `pwd` command, for
"present working directory".

For this introduction, we'll use the `$` as an abbreviated prompt, and
any lines that follow will be sample output,  as in

```
$ pwd
/gpfs1/home/g/r/grundoon
```

To go to a different directory, you use the `cd` command (change directory,
as in

```
$ cd /gpfs1/sw/examples/mri-data
```

to see what's there, you use the `ls` command (list),

```
$ ls
ds000102  ds000174
```

We will use the data in the `ds000102` subdirectory, so change there and list
the files.

```
$ cd ds000102
$ ls
annex-uuid                sub-02  sub-09  sub-16  sub-23
CHANGES                   sub-03  sub-10  sub-17  sub-24
dataset_description.json  sub-04  sub-11  sub-18  sub-25
derivatives               sub-05  sub-12  sub-19  sub-26
participants.tsv          sub-06  sub-13  sub-20  T1w.json
README                    sub-07  sub-14  sub-21  task-flanker_bold.json
sub-01                    sub-08  sub-15  sub-22
```
The output will likely have the entries that begin with `sub-` colored to
indicate that they are directories.  Uncolored entries are regular files.

To get more information about a file, use

```
$ ls -l dataset_description.json
-rw-r--r-- 1 bfauber vaccstaff 423 Jul 13  2018 dataset_description.json
```

The first part are the permissions, then something called the link count,
then the owner, then the group owner, the size, the date the file was last
modified, and finally the name.

To see extra information about a directory rather than the contents, use
the additional `d` option; for example,

```
$ ls -ld sub-01
drwxr-xr-x 4 bfauber vaccstaff 4096 Oct 13  2025 sub-01
```

The first character in the permissions list is the file type.  For the
`dataset_description.json` file, that's a `-`, and for the directory is is a
`d`.  Those are the most common.  There are then three groups of three
characters, and the possible permissions are `r` for read, `w` for write,
and `x` for execute.  The first group applies to the owner, the second to the
group owner, and the third to everyone no the owner or a member of the owning
group.

To return to your home directory, use

```
$ cd ~
```

You cannot make changes to the sample data where it is, so you should create
a directory for it using the `mkdir` command and change there, as in

```
$ mkdir ds000102
$ cd ds000102
```

To copy a single file, you use the `cp` command followed by what to copy then
to where.  There are two special directories called 'dot' (`.`) and dot-dot
(`..`).  The dot directory is the current one, and the dot-dot directory is
the one that contains the current one.  So, we will copy the `CHANGES` file
from the example to our project directory with

```
$ cp /gpfs1/sw/examples/mri-data/ds000102/CHANGES .
$ ls -l
-rw-r--r-- 1 grundoon pi-grundoon 137 May  8 09:53 CHANGES
```

You can see that the owner, the group owner, and the date have all changed
from the original.

We don't really need the `CHANGES` file, so to remove a file, use the `rm`
command, as in,

```
$ rm CHANGES
```

We do want to copy at least one subject, though.  We can do that with the
`-R` option to the `cp` command.  We might also want to preserve the date
and time of the original file (rather than the date/time we copied it), which
can be done with the `p` option.  Those can be combined into `-Rp`.  So,
let's copy the whole `sub-01` directory with

```
$ cp -Rp /gpfs1/sw/examples/mri-data/ds000102/sub-01 ./
```
(Note:  I add the trailing `/` character to make the dot more visible.  The
result is the same as with just the dot.)

Let's see what we have.  Here is what I did.  By now, you should know what
each command does.  The one thing that deserves comment is `../func`, which
means the `func` directory in the directory immediately above the current
directory.

```
$ ls
sub-01

$ cd sub-01/
$ ls
anat  func

$ cd anat
$ ls
sub-01_T1w.nii.gz

$ cd ../func
$ ls
sub-01_task-flanker_run-1_bold.nii.gz  sub-01_task-flanker_run-2_bold.nii.gz
sub-01_task-flanker_run-1_events.tsv   sub-01_task-flanker_run-2_events.tsv
```

## Software on the VACC

The administrators of the VACC install a lot of software for you to use.
However, some software packages do not get along, so a way to use just what
you need is needed.

You will use the `module` command to configure the software you need for the
work at hand.  See the VACC documentation about the `module` command at
[Installed Software Modules](https://www.uvm.edu/vacc/docs/start_guide/modules/)
for more details.

For the first real MRI command, we will need the FSL package.  To load it use

```
$ module load fsl
$ module list
Currently Loaded Modules:
  1) fsl/6.0.7.14
```

In a functional MRI study, there are two types of images from a scanning
session, typically: an anatomical, sometimes called structural, image of
the brain, and the functional images.  We'll start with the structural
image and what is called 'skull stripping' or 'brain extraction'.  FSL provides
the `bet` command for this purpose.

For the first example, change to the `anat` directory for your example
subject.  We'll follow the procedure used in Andy's Brain Book, and specify
a fractional intensity threshold, but we'll also ask for a mask.

```
$ bet2 sub-01_T1w.nii.gz sub-01_T1w_brain_f02.nii.gz -f 0.2 -m
$ ls
sub-01_T1w_brain_f02.nii.gz              sub-01_T1w.nii.gz
sub-01_T1w_brain_f02.nii.gz_mask.nii.gz
```
## Recap of what you should have learned

You should now be able to change directories and make new ones, look at at
what's in them, copy files and directories, remove files, load the fsl package
for use, and run the program to skull strip an anatomical image.

