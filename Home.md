Welcome to the **ROMSEnsemble.jl** wiki!

## Prerequisites

The **ROMSEnsemble.jl** package is configured using a single, and relatively short YAML configuration file, but it requires a working [ROMS](https://www.myroms.org) setup and a ROMS executable compiled with the `VERIFICATION` option. It also requires data to be assimilated, in the form of a [ROMS observation file](https://www.myroms.org/Workshops/4DVAR2019/Tutorials/Tutorial_10_2019.pdf). Once you can run your ROMS executable with your observation file, your ROMS setup is ready.

The second prerequisite is workload manager (typically installed on larger cluster computers). **ROMSEnsemble.jl** currently supports the [Slurm](https://slurm.schedmd.com/) workload manager and specifically the `sbatch` and `srun` commands. Once you can submit and run your ROMS executable with your observation file using `sbatch` or `srun`, you should be ready to test **ROMSEnsemble.jl**.

## Create a Julia-based assimilation function

**ROMSEnsemble.jl** starts and stops ROMS and modifies ROMS input and output, but it does not perform data assimilation. Instead, it passes ROMS output (an ensemble of model states or parameters) and relevant observations to an assimilation function. This assimilation function performs the data assimilation and writes the modified state back to a file or returns the modified parameters. **ROMSEnsemble.jl** only provides a stub of an assimilation function, which does not do anything but print information about its input.
```
function af_stateestimation_stub(cycle::Int, iter::Int, mod_values::Array{Float64, 2}, obs_values::Array{Float64, 1}, rstfiles::Array{String, 1}, obs_info::Dict{String, Any})
    @info """input:
               cycle: $(cycle)
           iteration: $(iter)
          mod_values: $(size(mod_values)) matrix
          obs_values: $(size(obs_values)) vector
            rstfiles: $(size(rstfiles)) vector of file names
            obs_type: $(size(obs_info["obs_type"]))
    """
end
```
Note that the function stub allows you to run **ROMSEnsemble.jl**, just that the model state is not adjusted, and the analysis ensemble is identical to the forecast ensemble. 

To perform data assimilation, copy the stub, rename and modify it so that it performs data assimilation. For state estimation, write the updated model state back into the ROMS restart files provided using the `rstfiles` argument.


## Set up the configuration

Once everything is in place, create a configuration file and use **ROMSEnsemble.jl**'s `run` command to start the experiment. Here is an example configuration file: 
<details>
<summary>view configuration</summary>

```
%YAML 1.2
---
# A description of all configuration parameters is shown in the Wiki.

# The ROMS executable to use for the ensemble simulations.
executable: "$HOME/romsensemble/romsM"

# ROMS main text-based input file (previously referred to as the "ocean.in" file).
# Note that this is a template file that will be copied, the original will remain unchanged by ROMSEnsemble.jl.
# The `paramchanges_ocean` parameter (below) can be used to make changes to the ROMS parameters in all
# copies.
ocean_in: "$HOME/romsensemble/romsinfiles/ocean.in"

# Changes to the template `ocean_in` file (optional). Each key must correspond to a parameter in the file
# specified by `ocean_in`.
# These modifications are only applied to copies of the file specified by `ocean_in`, the original file will
# remain unchanged.
paramchanges_ocean:
    TITLE: "ROMSEnsemble run"
    NtileI: 4
    NtileJ: 5
    NHIS: 96
    DT: 300

# ROMS biological input file containing parameters for the biological model (optional: not required for
# physics-only run without a coupled biological model).
# Note that this is a template file that will be copied, the original will remain unchanged by ROMSEnsemble.jl.
bio_in: "$HOME/romsensemble/romsinfiles/npzd_iron.in"

# ROMS data assimilation input file containing parameters for configuring data assimilation, including the
# observation file.
# Note that this is a template file that will be copied, the original will remain unchanged by ROMSEnsemble.jl.
s4dvar_in: "$HOME/romsensemble/romsinfiles/s4dvar.in"

# The ROMS observation file which includes observations for the length of the full data assimilation run.
# ROMSEnsemble.jl slices this file and provides only the observations belonging to the current data assimilation
# cycle to the assimilation function.
# The original file will be copied and not modified by ROMSEnsemble.jl.
obsfile: "$HOME/romsensemble/data/observationfile.nc"

# The ROMSEnsemble.jl run directory, used to temporarily store copies of ROMS input files and ROMS output files.
# Relevant output files will be copied to `storagedir` at the end of each assimilation cycle.
# Unless it is specified as an absolute path, `rundir` is considered to be relative to Julia's current working
# directory.
# This directory will be created if it does not exist and ROMSEnsemble.jl may delete and overwrite files in this
# directory!
rundir: "run"

# The ROMSEnsemble.jl storage directory, used to store ROMS output files. Relevant output files will be copied
# from `rundir` at the end of each assimilation cycle.
# This directory will be created if it does not exist and ROMSEnsemble.jl may delete and overwrite files in this
# directory!
storagedir: "output"

# A prefix that is appended to the filename of ROMS output files.
file_prefix: "romsens"

# The initial conditions used for the ROMSEnsemble.jl ensemble run.
# These can be specified as a single file name (all ensemble members start with the same initial conditions),
# a glob-expression to be expanded (e.g. "initial_conditions/ini*.nc"), or an array containing the individual
# file names (e.g. ["ic/ini01.nc", "ic/ini02.nc", "ic/ini03.nc"]). Note that in the latter two cases, the
# number of files must match the size of the ensemble `n_ens` (below).
initial_conditions: "$HOME/romsensemble/initial_conditions/ini*.nc"

# The length of a spinup in units of days, set to 0 for no spinup.
spinup_days: 0

# The number of ensemble members.
n_ens: 5

# The function performing the data assimilation. See the function stubs
# `ROMSEnsemble.af_stateestimation_stub`
# for reference.
assimilation_function: "ROMSEnsemble.af_stateestimation_stub"

# The length of each data assimilation cycle in days.
# Note that instead of specifying `cycle_length` and `num_cycles`, the stop dates between cycles can also
# be specified with the `stopdates` option.
cycle_length: 4

# The number of data assimilation cycle to run.
num_cycles: 1

# The data assimilation type: use "state" for state estimation, and "parameter" for parameter estimation.
estimationtype: "state"

# The cycle setup, determining the number of iterations or "outer loops" to perform in each cycle and how
# many of the ensemble members to run. This can be a `String` or a vector of integers.
# "EnKF" is equivalent to [`n_ens`, `n_ens`], i.e. run the full ensemble forward, perform data assimilation,
# then run the full (updated) ensemble forward to the end of the cycle.
# When `cycle_setup` is specified by a vector, the `noassimlastiter` variable determines if an assimilation
# step is performed in the last iteration (default: perform no assimilation in last iteration
# `noassimlastiter=true`)
cycle_setup: "EnKF"

# The variables to pass from the observation file to the assimilation function. These provide additional
# information about the observations, for example, the observation errors or observations locations, useful
# for implementing localization.
obsfile_variables: ["obs_type", "obs_error", "obs_Xgrid", "obs_Ygrid", "obs_Zgrid", "obs_depth"]

# The way to start each ROMS simulation of the ensemble. The strings "sbatch" and "srun" indicate the use of
# Slurm's sbatch and srun commands (see https://slurm.schedmd.com/).
# Alternatively, an instance of type `ROMSEnsemble.ROMSStarter` can be added to a compiled configuration
# dictionary in order to use a custom ROMSStarter.
ROMSStarter: "sbatch"

# The "sbatch" option for `ROMSStarter` requires the specification of a template sbatch script. The structure
# for this file is described in the wiki.
batchscript: "$HOME/romsensemble/data/sbatch_script.template"
```

</details>
This Wiki has [[a list of all supported parameters| Configuration parameters]] for **ROMSEnsemble.jl** configurations.

## Using `sbatch`

When using the `sbatch` command to submit jobs with **ROMSEnsemble.jl**, a special script format is required, which is described [[here| sbatch script format]].