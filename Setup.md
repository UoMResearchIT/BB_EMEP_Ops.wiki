# Code Repositories

- Workflow Setup and Submission Scripts: https://github.com/UoMResearchIT/BB_EMEP_Ops
- Working Space Input Archive: https://github.com/UoMResearchIT/EMEP-Workflow-Ops-Inputs

# Existing Working Space

An operational space on CSF3 has been setup in `/mnt/eps01-rds/turing_air_health`.

The workflow setup scripts are in `/mnt/eps01-rds/turing_air_health/BB_EMEP_Ops_NVIDIA`.

The working space inputs have been setup in `/mnt/eps01-rds/turing_air_health/Operational_Inputs/EMEP_Workflow_Ops_Inputs`.

# Dependencies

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

# Static Input Preparation

All static inputs are provided for this specific EMEP setup already. These are notes on the creation of the static inputs for preparation for other domains.

## Geogrid Input Files

To create these you will need:
1. WPS binaries
2. WPS working directory
3. Domain Namelist
4. Geogrid input library

The WPS binaries, WPS working directory, and Geogrid input library are all provided by the `apps/gcc/wps/4.5` module on CSF3. The binary directory is prepended to your `PATH` environment, while the WPS working directory and Geogrid input library are defined by the `WPS_RUNDIR` and `WPS_GEOG` environment variables, respectively.

The domain namelist should be called `namelist.wps`, and will look like:
```
&share
 wrf_core = 'ARW',
 max_dom = 2,
 start_date = '2020-12-23_00:00:00', '2020-12-23_00:00:00'
 end_date   = '2021-03-01_18:00:00', '2021-03-01_18:00:00'
 interval_seconds = 21600
 io_form_geogrid = 2,
/

&geogrid
 parent_id         =   1, 1,
 parent_grid_ratio =   1, 3,
 i_parent_start    =   1, 190,
 j_parent_start    =   1, 140,
 e_we              = 361, 121,
 e_sn              = 361, 121,
 geog_data_res = 'default'
 dx = 3000,
 dy = 3000,
 map_proj = 'lambert',
 ref_lat   =  54.0,
 ref_lon   =  -3.5,
 truelat1  =  54.0,
 truelat2  =  54.0,
 stand_lon =  -3.5,
 geog_data_path = './geog/'
/
```

Steps:
1. Load the WPS module:
   * `module load apps/gcc/wps/4.5`
2. Copy the WPS working directory
   * `cp $WPS_RUNDIR <your working directory>`
3. Link to the Geog input library (within your working directory)
   * `ln -s $WPS_GEOG geog`
4. Create / copy your namelist into `<your working directory>`
5. Run `geogrid.exe` within `<your working directory>`
   * `geogrid.exe` 

This will create the files `geo_em.d01.nc`, `geo_em.d02.nc`, etc.

## EMEP Input Library

Download the `catalog.py` script from EMEP github repository, and follow instructions to download your input dataset of choice.

### NAEI Emissions

NAEI emissions will need to be turned into netcdf data format, and stored within the EMEP input library in the `NAEI_raw_labeled` directory.

### Topography Files

Topographic data is taken from the WRF model domain. This should be stored in a netcdf file, as the variable `topography`, that will have a name such as `topoWRFUoM_UK_3km_d01`. This can be done using the script https://github.com/UoMResearchIT/EMEP_Operational_Scripts/blob/develop/operational_scripts/input_preparation/WRF_topography_for_EMEP/create_topography_file.py