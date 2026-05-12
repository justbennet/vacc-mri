## Structure of a cluster

A cluster is, essentially, just a collection of computers that are connected
by a network and that share a common network file system provided by one
or more file servers.  In the context of a cluster, each individual computer
is called a _node_, which is often a physical computer but may be a virtual
machine.

What makes the collection a cluster is software that you use to instruct
one or more of the computers to do things.  The software we use for this is
called Slurm, and there are two parts to controlling what is done on the
cluster:

* Job management:  Starting the requests, stopping them, and updating the
  information that the scheduler needs to schedule jobs

* Scheduling:  Figuring out when each of the requests can be run and then
  asking the job manager to start them when it is time.

## Types of nodes

The main types of nodes that you will interact with directly are login nodes
and compute nodes.  In addition to these, there are also nodes for the
***Slurm*** scheduler and job manager with which you interact only by using
commands that make requests of Slurm, e.g., start a job, request information
about jobs.

![Diagram of a simple cluster](img/diagram.png)
/// caption
**Diagram of a simple cluster**
///

### Login nodes

Login nodes are intended to be used as the interface to the cluster.
In the VACC cluster, login nodes are relatively small VMs.  On a login
node, you may prepare job scripts, install your own software if needed,
query the status of jobs, examine results.  Login nodes are not meant
to run your data analysis, simulation, machine learning program, etc.
Those should be run from a job.

### Open OnDemand nodes

There is also a node that runs the Open OnDemand software that presents a
web-browser based interface to many of the clusters capabilities.  The most
often used is the ability to run some applications using their graphical
interface; e.g., RStudio, Jupyter, Matlab.  It is important to understand
that the OnDemand node ***starts a job*** on cluster when an application
is run.

### Compute nodes

Compute nodes are all physical nodes with many processors and a lot of
memory, and they should be used for any long-running or computationally
or data intensive operations.

For those who use the Open OnDemand browser interface to the cluster,
any application run from the **Interactive Apps** menu  will be running
on a compute node.  However, if you choose "VACC Shell Access" from the
**Clusters** the OnDemand menu, that will open a session to a regular
login node.

### Slurm control nodes

There are also nodes that run the Slurm scheduling and job management
software that makes the cluster a cluster.  When Slurm commands are run,
these are the machines that provide the answer.
