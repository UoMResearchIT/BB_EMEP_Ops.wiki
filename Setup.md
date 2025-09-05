# Code Repositories

- Workflow Setup and Submission Scripts: https://github.com/UoMResearchIT/BB_EMEP_Ops
- Working Space Input Archive: https://github.com/UoMResearchIT/EMEP-Workflow-Ops-Inputs

# Existing Working Space

An operational space on CSF3 has been setup in `/mnt/eps01-rds/turing_air_health`.

The workflow setup scripts are in `/mnt/eps01-rds/turing_air_health/BB_EMEP_Ops_NVIDIA`.

The working space inputs have been setup in `/mnt/eps01-rds/turing_air_health/Operational_Inputs/EMEP_Workflow_Ops_Inputs`.

# Dependencies & Installation

## ERA5

This needs:
1. CDS API key
    * follow instructions here: https://cds.climate.copernicus.eu/how-to-api
    * save as `.cdsapirc` in your home directory
2. CDS-API python package (via conda)

## WPS

This needs:
1. WPS binaries
2. WPS input library

## WRF

This needs:
1. WRF, REAL, NDOWN binaries

## EMEP

This needs:
1. EMEP binary
2. EMEP input library

## Post Processing

This needs:
1. WRF-Python python package (via conda)

# Conda Package Installation

1. Change to the Conda environment directory:
   * `cd /mnt/eps01-rds/turing_air_health/Operational_Inputs/EMEP_Workflow_Ops_Inputs/CondaEnvironments`
2. Install environments:
   * `conda env create --file env-cdsapi.yml`
   * `conda env create --file env-wrfpython.yml`
