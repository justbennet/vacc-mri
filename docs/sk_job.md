# Skull strip job

We are now &endash; FINALLY! &endash; ready to create a job that will
skull strip all the subjects in the ds000102 study.

Let's review what we have to work with.

* We have a script that will print the names of all the subjects<br>
  `~/Projects/bin/print_sub_list.sh`

* We have a script that will print all the `bet2` commands that should be
  run<br>
  `~/Projects/bin/skull_strip.sh`

* We have a job script that will print 'Hello, world'<br>
  `~/hello.sh`

## What to put in the job script

Since we have a script that will run `bet2` on all subjects we can either
convert that to be a job script, or we can create a job script that runs it.

### Job script that runs other scripts

If we choose to run an existing script(s) from a job file, then we can modify
`~/hello.sh`. Copy `~/hello.sh` to `~/Projects/bin/sk_strip.sbat`.

```
cp ~/hello.sh ~/Projects/bin/sk_strip.sbat
```

Now edit `sk_strip.sbat`, remove the line `echo "Hello, world"`, and replace
it with

```
export PATH=$HOME/Projects/bin:${PATH}

skull_strip.sh
```

Make sure you are in your `output` directory and then

```
sbatch ~/Projects/bin/sk_strip.sbat
```
Output:
```
Submitted batch job 4367745
```
Let's now look at the output file using the `less` command.

```
less slurm-4367749.out
```

NOTE: Press the 'Q' key to exit `less`.  You can get help from less with the
'H' key.

The output should be what you expect.  The list of loaded modules, the
list of subjects to be run, and two lines for each subject that was 'run',
i.e., had the `bet2` command printed because we have the `echo` still
in front of the command.

Now that we've seen that the 'dry run' with `bet2` printed instead of run
works, we could remove the `echo` and run it.

### Convert the script to a job script

Instead of creating a separate job script that runs the script that does the
work, we could convert the work script to be a job script simply by copying
the Slurm preamble to the top of the existing script.

So, change to your `~/Projects/bin` directory.  Rather than modifying
`skull_strip.sh`, make a copy of it as `skull_strip_job.sbat`.

You can modify `skull_strip_job.sbat` to be a job script with `nano` by opening
it, deleting the first line (use Ctrl-K), then read the contents of
`~/hello.sh` into the file using Ctrl-R, then type the file name in the
box's prompt. Delete the `echo` line.

You will need to adjust the `#SBATCH` directives to change the job name and
the amount of time the job should be allowed to run.  We'll use one hour for
the time just to make sure we have enough, no matter what.

* Change the job name to `skull_strip`
* Change the time to `1:00:00`

Save the now modified ``skull_strip_job.sbat`.

Change back to your `output` directory.  Let's add an option to `sbatch` to
give a meaningful name to the job output file. Use the `--output=` option.
The `%j` tells Slurm to insert the JobID there.

```
sbatch --output=skull-strip-%j.out ../bin/skull_strip_job.sbat
```
Output:
```
Submitted batch job 4368333
```

For this job, the output file will be `skull-strip-4368333.out`.

That will have run very quickly because we still have the `echo` of the `bet2`
command.

Finally, remove the `echo` so `bet2` is the first thing on its line, and
resubmit the script.

You can use the `tail` command to follow the output as it goes by. Make sure
to use your own job number, not the example one. Ctrl-C will stop the `tail`
command.

```
tail -f skull-strip-4368357.out
```

Finally, you can check your work with

```
ls ~/scratch/ds000102/sub-??/anat/sub-??_T1w_brain_f02.nii.gz
```
to make sure that all the brain files got created.


