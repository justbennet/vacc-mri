# Introduction to MRI on the VACC

This workshop will cover the basics of MRI computing on the VACC cluster.

Cluster computing is, inherently, about submitting a sequence of commands
to be executed to a computer capable of executing them.  The VACC cluster
is designed to run _scripts_, which are files that contain a sequence of
commands that could be run by typing them at a command line.

It is quite common for MRI analyses to run many commands, and the same sets
of commands will usually need to be run on multiple subjects.  By using
scripts, you can be sure the same commands are run on all subjects, and that
you could run the exact same commands again, should you need to.  They
are also documentation of what you did, which is helpful for you and others
who might need to understand what you did.

