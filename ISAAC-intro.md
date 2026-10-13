<details>
<summary><h2 style="display:inline">List of topics</h2></summary>

[List from EPP 622 2026](https://github.com/mestato/EPP622_2026/wiki/ISAAC-topic-request-list):

* Basic intro to ISAAC, what it is, how its managed.
  - [x] available resources
  - [x] dtn1/dtn2/login/login1/login2
  - [x] When it's okay to use commands on the login nodes vs sbatching
  - [x] how to find help on the oit webpages
  - [x] where and how to file a ticket 
  - [x] filesystems - home dir, scratch, project space. what you get, how to see how much you’ve used up, how to request more (edited) 
  - [ ] how to buy in
  - [ ] Tennessee AI Initiative (ai-tenn)
* SLURM
  - [x] sphinx - do not need SLURM, use google calendar
  - [x] how does scheduling work?
  - [x] SLURM the header - all the things
  - [x] how to find the right partition and qos
  - [ ] if its a your computer issue vs a server issue
  - [x] how to see if your jobs are running
  - [ ] sshing into specific nodes to check on your jobs
    - [ ] side note for GPUs - monitor GPU resources with nvidia smi
  - [ ] other important slurm commands to know
* Interactive resources including ISAAC on demand
  - [x] jupyter and rstudio

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Getting started and navigating the HPSC website</h2></summary>

1. [Request an account](https://portal.acf.utk.edu/user_requests/new_user/welcome/) (You've already done this)
2. Go to the [Submit a HPSC Request](https://utk.teamdynamix.com/TDClient/2277/OIT-Portal/Requests/ServiceDet?ID=45020&_gl=1*2w3neb*_ga*MjUyNjc4NzIyLjE3MjEyMjc2NjE.*_ga_275S8CRNYW*MTcyMjUzMTMyOS40MC4xLjE3MjI1MzE1MTIuMC4wLjA.) link and ask for a new project (this may only be performed by PIs). By default this will produce a 1TB directory in addition to the designated home and scratch directories. If more space is required consider submitting additional help tickets.

Let's check out the [UTK HPSC](https://oit.utk.edu/hpsc/) page.

On the bottom left side navigation, there is a expandable link for ISAAC Next Gen:

<img width="315" height="622" alt="Screenshot 2026-10-07 at 10 45 38 AM" src="https://github.com/user-attachments/assets/a28cf480-cdcf-484b-9418-f9496655bb3a" />

This is where the useful information lives:

<img width="275" height="570" alt="Screenshot 2026-10-07 at 10 47 04 AM" src="https://github.com/user-attachments/assets/9c403e5e-de17-46f1-a31f-7adeeb6c8479" />

Click on File Systems to see the default user storage, split into the `home`, `scratch`, and `proj` categories:

<img width="897" height="455" alt="Screenshot 2026-10-07 at 10 49 13 AM" src="https://github.com/user-attachments/assets/c94b2b92-a414-4010-8524-e5308380a90d" />

Let's log on to isaac to see our storage limits!

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">ISAAC-NG overview</h2></summary>

- The acronym:  
  - **I**nfrastructure for **S**cientific **A**pplications and **A**dvanced **C**omputing
- ISAAC is a high performance computing (HPC) cluster managed by the High Performance & Scientific Computing (HPSC) group of the Office of Innovative Technologies (OIT)
- [Currently there are 259 nodes with 18,168 total cores](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/system-overview-cluster-at-kpb/)

<img width="849" height="544" alt="Screenshot 2026-10-12 at 10 17 37 AM" src="https://github.com/user-attachments/assets/572bc55a-643f-421f-8dad-e22a29e187d9" />

Example image of HPC from ornl.gov.

<img width="1075" height="250" alt="Screenshot 2026-10-12 at 10 19 02 AM" src="https://github.com/user-attachments/assets/a49a8caf-31a3-470c-a1f8-d431e52165c8" />


<img width="1075" height="311" alt="Screenshot 2026-10-12 at 10 19 23 AM" src="https://github.com/user-attachments/assets/fcfbb9cf-4f9e-481e-829f-a1795f6b6dde" />


<img width="1075" height="332" alt="Screenshot 2026-10-12 at 10 20 11 AM" src="https://github.com/user-attachments/assets/9a5bc6ef-91ea-4a19-9133-af31f4e34b63" />


<img width="1075" height="479" alt="Screenshot 2026-10-12 at 10 20 32 AM" src="https://github.com/user-attachments/assets/95479f79-9aa7-4f97-b027-b0792e9424ba" />


<img width="1075" height="537" alt="Screenshot 2026-10-12 at 10 20 58 AM" src="https://github.com/user-attachments/assets/330ed709-9a01-4c94-a8e5-17df6b47f895" />

### Logging in

Log into Isaac Next Gen. After your password, it will send you a Duo push.
```bash
ssh <yourusername>@login.isaac.utk.edu
```

Notes
* You can actually provide `login1` or `login2` at this step to always go to a specific login node.
* You should never run jobs on the login node! It is only to set up your scripts to launch your jobs through the scheduler.
* Keep the [documentation](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/system-overview-cluster-at-kpb/) handy!
* The [user portal](https://portal.acf.tennessee.edu/) will enable you to see what projects you are a part of and where you can store data and how much
* You should be a part of ISAAC-UTK0505 and see storage at /lustre/isaac/proj/UTK0505
* By default, SLURM scheduler assumes the working directory to be the directory from which the jobs are being submitted

### Check your current disk use

This command should give you a breakdown, per project, of your disk use footprint (as well as the maximum limits based on your account).

```bash
checkquotas24
```

### What kinds of things *can* we run on the login nodes?

- Simple, low memory file checking/organization commands:
  - cd / mkdir / htop
  - mv / cp (as long as files aren't enormous, then use data transfer nodes)
  - head / tail / cat / zcat
  - nano / vim (as long as files aren't enormous)

- Avoid:
  - Running bioinformatics tools
  - About any tool you'd import / load

If in doubt, check htop (hit `u` and start typing your username).

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">QOS and partitions</h2></summary>


Okay, so we know how to access the login node of ISAAC-NG, and we understand the limitations of storage space in home, scratch, and proj. Suppose we want to actually do some work.

Every job on the cluster requires (as a bare minimum) three pieces of information:
- Account (you'll likely have 2+ right now, you must specify which one)
- Partition
- QOS

<img width="1075" height="323" alt="Screenshot 2026-10-12 at 10 27 37 AM" src="https://github.com/user-attachments/assets/eebdee07-8c47-4202-8bb9-039de85f032a" />


<img width="1075" height="535" alt="Screenshot 2026-10-12 at 10 28 11 AM" src="https://github.com/user-attachments/assets/0172bf87-e476-4c66-92ad-ee3508ff3e2e" />


[Running jobs documentation](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/running-jobs-new-cluster-kpb/)

Opportunistic partitions as of November 2024:

|      Name    |  Priority |      MaxTRES |    MaxWall  |    MaxTRESPU  |MaxJobsPU |MaxSubmitPU|
|----------    |---------- |------------- |-----------  |-------------  |--------- |-----------|
|    campus    |         1 |       node=6 | 1-00:00:00  |      node=6   |     48   |      96   |
|campus-gpu    |         1 |       node=2 | 1-00:00:00  |  gres/gpu=4   |      3   |       6   | 
|     condo    |        10 |              |30-00:00:00  |               |    150   |     250   |
|      long    |         2 |              | 6-00:00:00  |      cpu=96   |     12   |      18   |
|campus-bigmem |         1 |       node=1 | 1-00:00:00  |      node=1   |      4   |       8   |
|long-bigmem   |         2 |       node=1 | 6-00:00:00  |      node=1   |      2   |       4   |
|  genomics    |         2 |       node=1 | 7-00:00:00  |      node=1   |      2   |       3   |
|     short    |         1 |              |   03:00:00  |      cpu=64   |     12   |      18   |

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">What resources do I have access to?</h2></summary>

This command will list all of your projects and which QOS each has access to:
```bash
sacctmgr -p show assoc
```

### How can I learn more about the resources?

If you want to learn more about a given qos governing a partition, you can use `sacctmgr` to learn more:
```bash
sacctmgr show qos where name=campus
```

You can use a comma-separated list of qos to return multiple qos summaries and edit the format of the output:
```bash
sacctmgr show qos where name=campus format=Name,Priority,MaxTRES,MaxWall,MaxTRESPU,MaxJobsPU,MaxSubmitPU
```

`PU` means `per user`.

- MaxTRES : resources for a single job
- MaxWall : walltime for a single job
- MaxTRESPU : total resources across running jobs
- MaxJobsPU : number of running jobs
- MaxSubmitPU : number of pending + running jobs

You can also return a summary of the entire partition using `scontrol`.
```bash
scontrol show PartitionName=campus
```

You can also get an enormous list of partitions on the cluster:
```bash
showpartitions
```

But what if we want to learn a bit more about the actual nodes underlying these partitions?
```bash
sinfo \
--Format statecompact,gres,GresUsed,cpusstate,partition,nodes,nodelist \
--partition=campus-gpu,campus-gpu-bigmem,campus-gpu-large,long-gpu,ai-tenn
```

- A: Allocated (in use by jobs)
- I: Idle (available)
- O: Other (unavailable, e.g. node is down, drained, or otherwise not usable)
- T: Total

The OIT HPSC ISAAC-NG [Running Jobs](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/running-jobs-new-cluster-kpb/) link has some very helpful additional commands, including some custom to ISAAC.
```bash
isaac-sinfo | grep gpu
```

This is overkill, but lots of info you can parse through about the nodes/partitions of ISAAC-NG.
```bash
cat /etc/slurm/slurm.conf
```

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Running jobs on the queue</h2></summary>

Wow, we've talked a *lot* about the resources, but what is the scheduler and queue, and how can we just run a job?

Here is the queue:
```bash
squeue -o "%.20i %.11P %.8j %.1u %.10M %.12l %.6D %.5C %.7m %.12q %.12R %.2t"
```

Note the `R` and `PD` status of the running and pending jobs, respectively.


Go to the project directory and make a practice directory:
```bash
cd /lustre/isaac24/proj/UTK0505/$USER
mkdir -p isaac_ng_practice
cd isaac_ng_practice
```

### Simple example - single sbatch command on the command line

Lets just get a quick test command going
```bash
echo Worked! > output.txt
```

Lets try to run exact same command through the scheduler.

In first.sbatch, add:
```bash
#!/bin/bash
#SBATCH -J intro_to_isaac
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ISAAC-UTK0505
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:10:00

zcat /lustre/isaac24/proj/UTK0505/module3_data/AppSpring2.fq.gz | wc -l
```

The directives at the top beginning with `#SBATCH` tell the job scheduler about this job, including what kind of resources it needs. This can be tricky - you need to know how many threads and how much RAM your job will take, so that you request a sufficient amount. Here, we requested a single cpu for 10 minutes. We provide the class account `ISAAC-UTK0505` and the `short` qos and partition. The -J field is a job name, which is quite useful.

Submit the script:
```bash
sbatch first.sbatch
```

To see where your job is in the queue
```bash
squeue -u <yourusername>
```

...or
```bash
squeue --me
```

Did it work? Do you see `sbatch_output.txt`? What is the slurm file that got created?

In general, all SBATCH scripts will be set up this way:

```bash
#!/bin/bash
#SBATCH -J intro_to_isaac
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ISAAC-UTK0505
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:10:00

< your commands go here >
```


Other common SBATCH header params include:
```bash
#SBATCH --error <path_to_file>  # where to write stderr
#SBATCH --output <path_to_file> # where to write stdout
```

A note on memory:
```bash
#SBATCH --mem 20G
```

From the [HPSC page on running jobs](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/running-jobs-new-cluster-kpb/):
> Memory is tied to number of cores. If you require more memory for your job, then you will need to request more tasks or cores. Bigmem nodes pin a minimum of 32 GB of RAM per core, whereas non-bigmem nodes pin a minumum of 3.8 GB of RAM per core.


</details>


---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Software availability</h2></summary>

ISAAC-NG has many pre-installed software options available. Always check the documentation for a given tool to see what the newest version is, but it never hurts to see what's already available in the software system.
```bash
module avail
```

BWA is something we use a lot, let's see if its installed
```bash
module avail bwa
module load bwa
bwa
```

You can manually unload software:
```bash
module unload bwa
```

Given that software may be out of date, it's worth noting that ISAAC-NG has a dedicated apptainer install:

```bash
apptainer --version
```

Extending the sbatch scripts we've used above, we can load modules or call commands in our script, as long as they're available.

```bash
#!/bin/bash
#SBATCH -J load_module
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ISAAC-UTK0505
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:10:00

# We can load bwa within an sbatch script
module load bwa

# Then we can call the command "bwa"
bwa
```

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">How can I see / cancel my running or pending job(s)?</h2></summary>

The basic way to see jobs in the queue is:
```bash
squeue -u <yourusername>
squeue --me #same as above, less typing
```

Using the job id from above, kill a job in the queue using:
```bash
scancel <job_id>
```

To get a nice summary of all of your currently running jobs including **job id** (i), **partition** (P), **job name** (j), **cpus** (C), **memory** (m), and **qos** (q).
```bash
squeue -o "%i %P %j %C %m %q" --me
```

Get a lot of information about a job in the queue.
```bash
scontrol show job <job_id>
```

Modify the sbatch header to create explicit log files for stdout and stderr. You can also modify `--mail-type` to include "BEGIN".
```bash
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=<YOUR EMAIL>@<YOUR EMAIL>
```

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Requesting an interactive node</h2></summary>

For an immediate interactive node in your current directory, `srun` will accomplish the exact same as `salloc` (explained below) but will connect you immediately with a node without manually connecting and disconnecting.

```bash
srun --account ISAAC-UTK0505 --partition=short --qos=short --nodes=1 --cpus-per-task=2 --mem=8G --time=0-01:00:00 --pty /bin/bash
```

Another way to get an interactive session is via `salloc` where slurm will reserve a node for you:

```bash
salloc --account ISAAC-UTK0505 --partition=short --qos=short --nodes=1 --cpus-per-task=2 --mem=8G --time=0-01:00:00
```

This will produce a message similar to *Nodes il1340 are ready for job*, but the node will be different depending on what's available. To connect you can use:

```bash
ssh <node name from above>
```

Once you connect, you'll see the prompt shows your username@node. To exit simply type `exit`. You may have to type `exit` a second time or `scancel` the allocation to free up the resource.

If you have **any** job running in the queue, it is also possible to ssh into it from the login node:
```bash
ssh <name of node>
```

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Deciding on bioinformatics resources</h2></summary>

How to decide which settings to use for a job:
- Check documentation for recommendations on num CPUs, memory, etc.
- Check syntax, run on short qos
- Estimate start time sbatch --test
- Factors to consider before deciding on a partition/qos:
  - Read github issues/documentation for recommended max memory needed.
  - See if there's any documentation for how long the job will take.
  - Does the tool have the ability to resume a failed job?
- Parsing common slurmstepd error messages and log files

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Which partition will work the fastest for my job?</h2></summary>

### Node status overview

If we want to see a summary of the nodes and the CPUs on each that are Allocated, Idle, Other, Total (A/I/O/T). 
```bash
sinfo --Format statecompact,cpusstate,partition,nodelist --partition=campus,short
```

### Empirical test

Make a new sbatch file called `test_short.sbatch` with the following content:

```bash
#!/bin/bash
#SBATCH -J bwa
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ACF-UTK0011
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00

sleep 600
```
> [!NOTE]
> _Don't run this with sbatch just yet!_

Now make another file called `test_campus.sbatch`. It might be helpful to just use `cp` from the previous file.

```bash
#!/bin/bash
#SBATCH -J bwa
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH -A ACF-UTK0011
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 01:00:00

sleep 600
```

> [!NOTE]
> _Don't run this with sbatch just yet!_


Now, using the `--test-only` flag, let's see which partition will run first with the exact same resource requests:

```bash
sbatch --test-only test_short.sbatch
sbatch --test-only test_campus.sbatch
```

*CHALLENGE*

Pick out a few more partitions/qos combinations (remember you can see your partitions using sacctmgr command above). Using the `sbatch --test-only` approach, which partition is going to take the absolute longest to begin?

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Submitting a HPSC ticket</h2></summary>

Go to [this link](https://utk.teamdynamix.com/TDClient/2277/OIT-Portal/Requests/Service/45020/High-Performance-Scientific-Computing) and select the "Submit a HPSC Request" button:  


<img width="335" height="68" alt="Screenshot 2026-10-12 at 1 13 38 PM" src="https://github.com/user-attachments/assets/2af4dd0f-ea2c-4f13-9f61-44e13dd85dd3" />


Fill out your department name and title for the issue, then select ISAAC-NG and **choose the most sensible category** for your issue:


<img width="835" height="470" alt="Screenshot 2026-10-12 at 1 15 06 PM" src="https://github.com/user-attachments/assets/042efe59-4ee7-43e5-bdb3-1db7bf5d43fc" />


General guidance on what to type:
- What were you trying to do?
  - Run a tool? Which version? How was it installed/used?
  - Use an HPC resource? Which one?
- What was the **exact** command(s) that you tried?
- What was the **exact** error or behavior that happened?

OIT will be able to solve your issue 10x faster if you provide these baseline troubleshooting starting points.

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Multiple jobs - array script</h2></summary>

Return to your analysis directory from last lab.

```bash
cd /lustre/isaac24/proj/UTK0505/$USER/isaac_ng_practice
```


`Task arrays` are great but the scheduler assumes all data can be referred to by a convenient range of numbers, in this case 1 to 2. Let's see how this works. In array.sbatch, put
```bash
#!/bin/bash
#SBATCH -J array_test
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0505
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:10:00
#SBATCH --array=1-2

echo "${SLURM_ARRAY_TASK_ID}" > ${SLURM_ARRAY_TASK_ID}.txt
```

What is SLURM_ARRAY_TASK_ID in this script and what is it doing?



<details>
  <summary>Click to see the answer</summary>

> The `SLURM_ARRAY_TASK_ID` variable is created when the job is run with `sbatch`. This variable depends on the range specified in `--array` and even though it appears only once in the above script it will run all of the the commands (echo in this example) for each and every task id.

</details>

Note we are using --cpus-per-task=4, we'll investigate later if these cpus are split amongst the tasks or if each task receives 4 cpus. 

Submit the script
```bash
sbatch array.sbatch
```

New files are created, showing the array of 2 jobs. And new slurm output file names. Check them out. What do you see?

<details>
  <summary>Click to see the answer</summary>

  > There should be 2 `.txt` files from 1-4 and 4 slurm.out files with the job_id and corresponding `SLURM_ARRAY_TASK_ID` in the title.

</details>



But our actual files aren't named 1-2. We can make aliases OR we can use some more clever sed. 

Start by putting those names in a file:
```bash
ls /lustre/isaac24/proj/UTK0505/module3_data/*.fasta > filenames.txt
```

You can check it worked with nano or cat.

Now tweaking the submission script. First, we'll use sed to take the number provided from ${SLURM_ARRAY_TASK_ID} and pull out the corresponding line number in filenames.txt.

Try it out quick and see how it behaves (sed is printing the line number 2):
```bash
sed -n -e "2 p" filenames.txt
```

So, we'll use sed inside our sbatch script to create the output filename (using a regex and the input filename).
In array.sbatch, put:

```bash
#!/bin/bash
#SBATCH -J bwa
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0505
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:10:00
#SBATCH --array=1-2

infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)

outfile=$( basename $infile | sed 's/.fasta/.stats/' )

grep -c "^>" $infile > $outfile
```

This will request 2 simultaneous jobs, each with --cpus-per-task=4.

Submit and see if it worked. 

What happens when you use `squeue --me`?

<details>
  <summary>Click to see the answer</summary>

> You should have 2 running jobs, each with an identical `JOBID` prefix and a suffix corresponding to the `SLURM_ARRAY_TASK_ID`. Cool! 

</details>

</details>

---------------------------------------------------------------------------------------------------------------------------------------

<details>
<summary><h2 style="display:inline">Final demonstrations (time-permitting)</h2></summary>

A list of useful commands and topics to mention:
- transferring data with dtn[12]
- tour of resources
  - [Open OnDemand](https://oit.utk.edu/hpsc/)
  - Open OnDemand RStudio
    - (don't forget .libPaths(c("/lustre/isaac24/scratch/<user>/R", .libPaths())) )
  - Open OnDemand Jupyter
  - Open OnDemand shell
  - Open OnDemand file browser
  - Globus

</details>
