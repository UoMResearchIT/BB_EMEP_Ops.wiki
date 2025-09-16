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
    * create this following the conda package installation instructions below.

## WPS

This needs:
1. WPS binaries
2. WPS working directory
3. Geogrid domain files

The WPS binaries and working directory are provided by the `apps/gcc/wps/4.5` module on CSF3. The binary directory is prepended to your `PATH` environment, while the working directory (which is copied by the scripts) is defined by the `WPS_RUNDIR` environment variable.

The Geogrid domain files are pregenerated for the domain, and stored in the working space input directory.

## WRF

This needs:
1. WRF, REAL, NDOWN binaries
2. WRF working directory

These are provided by the `apps/gcc/wrf/4.5` module on CSF3. The binary directory is prepended to your `PATH` environment, while the working directory (which is copied by the scripts) is defined by the `WRF_RUNDIR` environment variable.

## EMEP

This needs:
1. EMEP binary
2. EMEP input library

The EMEP binary is precompiled for this setup, and stored in the working space input directory.

The EMEP input library has been downloaded from the EMEP server. It has had NAEI emission data added, as well as topography data files for each EMEP domain. This combined library is stored in the working space input directory.

## Post Processing

This needs:
1. WRF-Python python package (via conda)
    * create this following the conda package installation instructions below.

# Conda Package Installation

1. Change to the Conda environment directory:
   * `cd /mnt/eps01-rds/turing_air_health/Operational_Inputs/EMEP_Workflow_Ops_Inputs/CondaEnvironments`
2. Install environments:
   * `conda env create --file env-cdsapi.yml`
   * `conda env create --file env-wrfpython.yml`
