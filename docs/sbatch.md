# Defining a job

A job is just a set of commands that are run by the cluster when they are
***submitted*** using either the `sbatch` or `srun` commands.  Most often,
the commands to do the work you care about are contained in a file,
called a ***job script***, such as the `get_sub-01.sh` script you created
previously. The `sbatch` command submits the job to the Slurm software,
and you must include options that specify a number of things about the
job in addition to the commands that should be run by the job.

## Job options

For practical purposes, there are some options you should always use, which
are summarized here. Then we'll look at using them.

**How many physical computers to use: `--nodes`**

:   Some software is capable of using more than one physical computer to
    do its work.  Most MRI software is not capable of doing that, so this
    will almost always be set to one.

**How many copies of your program to run: `--ntasks-per-node`**

:   Software the can use more than one computer typically works by starting
    more than one copy of it. For MRI software, this will almost always also
    be set to one.

**How many CPUs (processors) each copy of your program can use: `--cpus-per-task`**

:   Many MRI analysis packages can use more than one processor/CPU on a
    computer, and that is specifed with this option. You should, however,
    check that your software can really use more than one. In general,
    you'll want to to be in the 1&ndash;4 range.

**How much memory should be available for the job to use: `--mem`**

:   How much memory will be needed depends both on what the software does
    and on your data. If not enough is requested, the job will be stopped
    (killed), and you'll get an 'out of memory' message. A good starting
    point for MRI analysis is to multiply the CPUs requested by four and
    request that many gigabytes.

**How long should your job be allowed to run: `--time`**

:   This sets the maximum amount of time that your job will be allowed to run
    before Slurm kills it.  This is required so that Slurm can allocate the
    block of time for your job among all the other jobs running or waiting.
    You want to make sure to request enough time but not so much that it
    will be hard to find a spot to run.

**A name to use when reporting on your job: --job-name**

:   This is a name to display when information about the job is requested.

**From which pool of computers to pick the node: --partition**

:   The computers are divided into groups called **partitions** and each
    partition has a maximum time that jobs can run. If you do not say
    which partition to use, the VACC cluster will use the `general`
    partition. That will almost always be sufficient for your work.

## Using job options

For our simple example of using `bet2` for skull stripping a single subject,
not much is really required, but we'll use that as the example, nonetheless.

The command to submit a job is `sbatch`. Options can be specified on the
command line when submitting a script of commands to run, or they can be
included in the script to run.

Let's look first at specifying options with the sbatch command.

We'll use the `hello.sh` script used as your first file created with `nano`.
To submit `hello.sh` to the cluster and tell Slurm to let it run for a
maximum of 10 minutes, you would use

```
$ sbatch --time=10:00 hello.sh
Submitted batch job 4360905
```

Slurm will create a file for the output that your script writes to the terminal
if you run it yourself called `slurm-NNNN.out`, where the `NNNN` will be the
actual job number printed when you submit.  So, for the job above, it will
be `slurm-4360905.out`.  If you look in your slurm output file, you will see
the same output as if you ran `hello.sh` at the prompt.

Specifying all the Slurm options on the command line leads to a long command
and there isn't a record of the options requested.  Therefore, it's usually
preferable to put them into the script being submitted with `sbatch`.

Use `nano` to edit the `hello.sh` file, and modify it so it looks like this:

```
#!/bin/bash

#SBATCH --time=10:00

echo "Hello, world"
```
This is functionally the same as add `--time=10:00` to the sbatch command,
and the option is specified the same way.  Anything that can be specified
as an option on the command line can be used with `#SBATCH`.

When the options are included in the script that contains commands to be
executed, all the `#SBATCH` directives must precede an actual commands.
Since `#SBATCH` begins with the `#` character, it is a comment to the shell,
so you can run the `hello.sh` script from the command line the same way as
before you added the Slurm directive.  This enables you to test the script
interactively (often on a subset of data) prior to submitting it as a job.

```
$ ./hello.sh
Hello, world
```

You can override any of the directives that appear in the script by adding
the option to the `sbatch` command.  For example, we could extend the time
with

```
$ sbatch --time=15:00 hello.sh
```
