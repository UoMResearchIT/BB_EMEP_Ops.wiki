## Checking Task progress

Queued and currently running jobs can be seen simply using the `squeue` command. The output will have this form:
```
          JOBID PRIORITY  PARTITION    NAME            USER     ST SUBMIT_TIME    START_TIME     TIME       TIME_LIMIT  NODES  CPUS NODELIST(REASON)
       11390854 0.0000012 hpcpool      EMEP-UK3-JulyAu mbessdl2 R  12/02/26 08:58 12/02/26 08:58 6:11:48    2-12:00:00      4   128 node[1035-1038]
       11353033 0.0000008 serial       DATA-3km-JulyAu mbessdl2 PD 10/02/26 13:02 N/A            0:00       1-00:00:00      1     1 (Dependency)
```

The status of finished jobs can be checked using the command `sacct -j <JOBID>`. This will return output in the form:
```
               JobID    JobName      User    Account               Start    Elapsed     AveCPU     MinCPU   TotalCPU Allo   NTasks      NCPUS     MaxRSS      State              NodeList 
-------------------- ---------- --------- ---------- ------------------- ---------- ---------- ---------- ---------- ---- -------- ---------- ---------- ---------- --------------------- 
            11353027 WRF-UK-Ju+  mbessdl2 hpc-dt-ta+      10/02/26 22:21   17:27:42                       23-02:51:+  160                 160             COMPLETED       node[1123-1127] 
      11353027.batch      batch           hpc-dt-ta+      10/02/26 22:21   17:27:42 23-02:45:+ 23-02:45:+ 23-02:51:+   32        1         32   7671332K  COMPLETED              node1123 
     11353027.extern     extern           hpc-dt-ta+      10/02/26 22:21   17:27:42                         00:00:00  160        5        160             COMPLETED       node[1123-1127] 
          11353027.0      orted           hpc-dt-ta+      10/02/26 22:21   17:27:42 20-05:38:+ 11-14:13:+   00:00:00  160        4        160   7141196K  COMPLETED       node[1124-1127] 
```

### Spotting Problems

If a job fails the job after that will be blocked (status `PD`) with the reason `DependencyNeverSatisified`.

You will need to check the job before that (using `sacct -j <JOBID>`) to see why the job failed. Common reasons include running out of disk space or compute time.


## Restarting the workflow

It's not recommended to resubmit all tasks. Instead you should identify which task failed, check the reason for this, and resubmit the batch job.

Batch job scripts will be in the running directories on scratch for each section of the workflow. These can be submitted using the command `sbatch <batch script name.sh>`. 

### Reset job dependency

Once the new batch job is running, you will need to re-queue the jobs which depend on that job completing successfully.

To change the dependency for a task use:
```
scontrol update job <blockedjobID> dependency=aftercorr:<formerjobID>
```

E.g., a new EMEP-UK3 job has been submitted, and `squeue` shows that the DATA-3km job is blocked due to `DependencyNeverSatisfied`:
```
          JOBID PRIORITY  PARTITION    NAME            USER     ST SUBMIT_TIME    START_TIME     TIME       TIME_LIMIT  NODES  CPUS NODELIST(REASON)
       11390854 0.0000012 hpcpool      EMEP-UK3-JulyAu mbessdl2 R  12/02/26 08:58 12/02/26 08:58 6:09:03    2-12:00:00      4   128 node[1035-1038]
       11353033 0.0000008 serial       DATA-3km-JulyAu mbessdl2 PD 10/02/26 13:02 N/A            0:00       1-00:00:00      1     1 (DependencyNeverSatisfied)
```
To set the DATA task to start after the EMEP task has finished we use the command:
```
scontrol update job 11353033 dependency=aftercorr:11390854
```
`squeue` will now show the DATA task to be waiting for a Dependency to finish:
```
          JOBID PRIORITY  PARTITION    NAME            USER     ST SUBMIT_TIME    START_TIME     TIME       TIME_LIMIT  NODES  CPUS NODELIST(REASON)
       11390854 0.0000012 hpcpool      EMEP-UK3-JulyAu mbessdl2 R  12/02/26 08:58 12/02/26 08:58 6:11:48    2-12:00:00      4   128 node[1035-1038]
       11353033 0.0000008 serial       DATA-3km-JulyAu mbessdl2 PD 10/02/26 13:02 N/A            0:00       1-00:00:00      1     1 (Dependency)

```