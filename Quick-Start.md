This page describes how to work with the existing instance of the tooling that has been setup on the CSF3 for running 'EMEP for AI' workflows.


To setup a model run:
1. Change directory to the operational scripts
   * `cd /mnt/eps01-rds/turing_air_health/BB_EMEP_Ops_NVIDIA`
2. Create a configuration file for your period of interest (usually named `<MONTH>_<YEAR>.txt`). An example is included below. In particular you will need to set:
   * `jobid`
   * `working_general_root` (**use scratch for this!!**) 
   * `output_general_root` (**use your RDS filespace for this**)
   * run start and end dates
```
jobid=July2024

working_general_root=~/scratch/EMEP_Turing_AQ_Automated/
output_general_root=/mnt/eps01-rds/turing_air_health/NVIDIA_Data/

start_year=2024
start_month=7
start_day=1

end_year=2024
end_month=7
end_day=6


### emep specific information
# input data set
emep_data=EMEP_input_v2019
# start dates for recording model chemical data
output_year=2024
output_month=7
output_day=1
```
3. Edit `RUN_setup_STEPS_1_to_5.sh` and `RUN_submit_batch_STEP_6.sh`, to list your configuration file in `SCENARIOS`
4. Run the setup script
   * `bash RUN_setup_STEPS_1_to_5.sh`
   * check for errors in setup
5. Run the submit script
   * `bash RUN_submit_batch_STEP_6.sh`
6. Wait
   * `squeue` will display the queued jobs

Once all the tasks have run, the final output data will be stored in the directory `/mnt/eps01-rds/turing_air_health/NVIDIA_Data`.