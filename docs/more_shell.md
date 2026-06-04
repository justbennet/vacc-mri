# More shell scripting capabilities

As we saw, `bet2` does not take long to run, so it will be fine to run it
for all the subjects in a single job. Before we do that, there are some
additional capabilities of the shell you'll want to know.

The rest of this page will show the shell capabilities (functions) needed
to do that. At the end, they will all be put together into an example
script that just prints the names of all the subject directories

## Prerequisite shell capabilities

### For loop

We want to run `bet2` once for each subject that we have.  We can phrase
that as "for each subject, run bet2". The shell enables this with something
called a **for loop**. Before we run a program that creates files we might
have to delete if we get something wrong, we'll write an example to make
sure we get the looping and such right.

In a for loop, you create a list of things, then for each item in that list
you do something. Here is a very simple example.  Note, at the shell
prompt, when you type a command that requires another command to conclude,
the prompt will change to `>` to indicate you are continuing the command.
The `for` must be concluded with a matching `done`. The semicolon on the
`for` line separates the `for` from the `do`. 

```
names="Frodo Sam"
for name in $names ; do
    echo "Hello, ${name}. Ready to go adventuring?"
done
```

```
for name in $names
do
    echo "Hello, ${name}. Ready to go adventuring?"
done
```

Some people prefer this way of doing `for` loops, which is exactly equivalent.
Use whichever you think is clearer to read.

### Subshells

A very useful thing to be able to do is to save the output of a command as
a variable, and that is done by enclosing the command inside parentheses
preceded by a dollar sign. That is called using a **subshell**.
For example, we could make a list of all the study directories in
`/gpfs1/sw/examples/mri-data` with

```
study_dir="/gpfs1/sw/examples/mri-data"
studies=$(ls $study_dir)
echo "These studies are available: $studies"
```

In our case, we want to make a list of all the subjects with skulls to
strip. We'll put the name of the directory that contains the data into
a variable and then use that

```
data_dir="/gpfs1/sw/examples/mri-data/ds000102"
cd $data_dir
ls
```
The output of that shows a lot more than just subject dirs, though.

### Shell wildcards

As you can see from running those commands, there is more there than just
the subject directories. So, we need a way to get just the list of subject
directories. This is best handled if you name your directories according to
a **pattern**, and in this case the pattern is `sub-` followed by two digits.

We can use what are called shell wildcards to get the list of justsubject
directories. Remember that `ls` has a `-d` option that will cause `ls`
to show only the directory name, not its contents.  We can combine that
will wildcards to get just the names of the subjects

There are three, increasingly specific wildcards that could be used here.
The most general is the `*` wildcard, which will match zero or more
characters. We could also use the `?` wildcard, which will match one of
any character. Finally, we could use `[0-9]` to match exactly one numeral.

```
ls -d sub-*
ls -d sub-??
ls -d sub-[0-9][0-9]
```

It's often best to use the most restrictive match so that something similar
but not what you want matching. We could, in this case, use `ls -d s*`, but
what would happen if we created a file called `sampled-subjects.txt`? We'll
put the list of subject directory names into a variable called `subs`.

```
subs=$(ls -d sub-[0-9][0-9])
echo $subs
```
As you can see from the output, all directory names are included and separated
by a space.

Each time you change directories, the name of the directory you were last in
gets stored in the variable `OLDPWD`. You can go back to your previous
directory with

```
cd $OLDPWD
```

Now we can combine the `cd` to get to the data directory with the `ls`
command to get the subject names by using a `;` to separate the two commands.
When we are done, we haven't changed directory -- that only happened in the
subshell.  That can be very useful.

```
pwd
subs=$(cd $data_dir ; ls -d sub-[0-9][0-9])
echo $subs
pwd
```

### Conditionals

The shell also enables you to do different things based on values of variables.
Those are done with a **conditional**.  One can compare text values and
numeric values. Checking whether something is true or false is a special case
of numeric comparison, where true is usually coded 0 and false anything else,
but often is coded as 1.  You can see a simple test by using this, which
sets a variable to a number, then checks whether another number is the same.

The `if` statement is another continued command, and it must have a concluding
`fi`.

```
num=4
test_num=5
if [ $num -eq $test_num ] ; then
    echo "It is true that $num equals $test_num"
else
    echo "It is false that $num equals $test_num"
fi
```

Available comparisons are:

| Shell comparison | Meaning |
|------------------|---------|
| `-eq` | equals |
| `-lt` | less than |
| `-gt` | greater than |
| `-le` | less than or equal to |
| `-ge` | greater than or equal to |

### Shell arithmetic

It's sometimes useful to be able to do arithmetic with the value stored
in a variable. For example, supposed you want to do something for the
first five items in a list of fifteen items? We can use a variable to
count which item in the list we are on.  Above, you created the `subs`
variable containing all the subject names. If we wanted to do something
just to the first five, we could use

```
# Set a counter variable to starting value
count=1
for sub in $subs ; do
  if [ $count -lt 5 ]; then
    echo "$sub is one of the first five, so I will do something"
  else
    echo "$sub is not one of the first five, skipping"
  fi
  count=$((count+1))
done
```
Note that, when you do that, it will go through all the subjects even
those beyond where you want to stop.

We can use the `break` statement to stop going through the list
when we've reached some point. Since we change the value of count after
we compare it, we need to change the `-lt` to `le`, so

```
# Set a counter variable to starting value
count=1
for sub in $subs ; do
  if [ $count -le 5 ]; then
    echo "$sub is one of the first five, so I will do something"
  else
    break
  fi
  count=$((count+1))
done
```

## Putting it all together

We now have all the tools to create a script that will create a
list of all the subjects. To use some of what we saw above, we are
going to print the list with 10 subjects per line.  Let's make it
`~/Projects/bin/print_sub_list.sh`.

```
#!/bin/bash

# Put the directory name in a variable
workdir=~/scratch/ds000102

# Change explictly to the working data directory
cd $workdir

# Get a listing of the directory names that are sub- followed by any
# two numerals
subs=$(ls -d sub-[0-9][0-9])

# Print the list of subjects, 10 or fewer per line
count=1
for sub in $subs ; do
    if [ $count -lt 10 ] ; then
        # the -n suppresses the new line
        echo -n "$sub "
        count=$((count+1))
    else
        # this will the one where we want to go to the next line
        echo $sub
        count=1
    fi
done
# insert a blank line after the list
echo
```

When that is run it should look like this.

```
[grundoon@vacc-login Projects]$ bin/print_sub_list.sh 
sub-01 sub-02 sub-03 sub-04 sub-05 sub-06 sub-07 sub-08 sub-09 sub-10
sub-11 sub-12 sub-13 sub-14 sub-15 sub-16 sub-17 sub-18 sub-19 sub-20
sub-21 sub-22 sub-23 sub-24 sub-25 sub-26 
```

