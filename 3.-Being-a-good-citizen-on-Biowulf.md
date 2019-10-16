See hpc.nih.gov to get a Biowulf account.   
[https://hpc.nih.gov/docs/accounts.html](https://hpc.nih.gov/docs/accounts.html)

Get a Globus account for transferring large files.   
[https://hpc.nih.gov/storage/globus.html](https://hpc.nih.gov/storage/globus.html)

To run jobs on Biowulf, you must designate them as interactive, batch or swarm


To run an interactive job on Biowulf, use the "sinteractive" command. You will see something like this on your screen.   

```bash
[username@biowulf ]$ sinteractive    
salloc.exe: Pending job allocation 34516111    
salloc.exe: job 34516111 queued and waiting for resources    
salloc.exe: job 34516111 has been allocated resources    
salloc.exe: Granted job allocation 34516111    
salloc.exe: Waiting for resource configuration    
salloc.exe: Nodes cn3317 are ready for job    
srun: error: x11: no local DISPLAY defined, skipping    
[username@cn3317 ]$     
```

swarm

batch

do not work on the head node!