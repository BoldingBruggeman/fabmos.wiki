## Introduction

The Transport Matrix Method was developed by Samar Khatiwala and co-authors ([Khatiwala et. al 2005](https://doi.org/10.1016/j.ocemod.2004.04.002); [Khatiwala 2007](https://doi.org/10.1029/2007GB002923)). The objective of the method is to reduce the time-consuming advection/diffusion step inherent in coupled General Circulation Models (GCMs) with biogeochemistry, thereby enabling longer simulations (e.g., to reach equilibrium state) and more simulations (e.g., for parameter estimation), without requiring excessive computational resources.

The theory behind TMM is described in the above papers. The take-home message for using the method is that the advection/diffusion step in a normal coupled model can be substituted by a (sparse) matrix-vector product. The key here is that the matrix is - very - sparse, allowing the product to be calculated efficiently with sparse matrix-vector multiplication methods. The vector contains the mapping of the 3D domain of a given state variable. Applying the matrix-vector product for each of the state variables in the biogeochemical model in sequence updates the variables to be ready for integrating the biogeochemical processes. 

Once the TMM's have been calculated for a given GCM,  in a given spatial resolution, the GCM is not used anymore. A number of [TMM configurations](http://kelvin.earth.ox.ac.uk/spk/Research/TMM/TransportMatrixConfigs/) are available for download.

## Using TMM within FABM-OS

1. Install FABM-OS as described [on the wiki](.#installation). Note that if you want to use biogeochemical models that are not included in [the fabm-plus distribution](https://github.com/fabm-model/fabm-plus), you need to [build fabmos from source](.#build-from-source).

2. Obtain transport matrices for your circulation of choice. A number of these are available from
[Samar Khatiwala](http://kelvin.earth.ox.ac.uk/spk/Research/TMM/TransportMatrixConfigs/). If you are starting from scratch,
we recommend downloading the MITgcm 2.8° global configuration (`MITgcm_2.8deg`). After downloading the TMM configuration,
extract it to a local directory.

3. Configure the simulation by providing a single Python run script.
[A number of examples of run scripts are available from the `fabmos` repository](https://github.com/BoldingBruggeman/fabmos/tree/main/examples/tmm).
The easiest way to get started is to download one of these and adapt it to your needs. The run script can be placed anywhere on your system; one option is to put it inside your directory with the extracted transport matrix (see previous step). 

   More information about each element in the run script is given [below](#anatomy-of-a-run-script).

4. Add your biogeochemical configuration. While the run script can include the entire biogeochemical configuration inline (e.g., [the simple tracer setup](https://github.com/BoldingBruggeman/fabmos/blob/main/examples/tmm/tracer_simple.py)), it is more common to use a standard FABM yaml file for this purpose. Typically this file is named `fabm.yaml`. This file can be placed anywhere on your system, as long as the run script is updated to explicitly point to your yaml file (the `fabm_config` argument to `fabmos.transport.tmm.Simulator`). A common choice is to keep it alongside your run script.

5. Run the simulation. First, open a terminal window (on Windows, open an "Anaconda prompt" from the start menu). In there, activate your FABM-OS environment:
   ```
   conda activate fabmos
   ```
   Now change to the directory with your downloaded TMM configuration, for instance:
   ```
   cd <DIR>/MITgcm_2.8deg
   ```
   Finally, execute your run script:
   ```
   python <RUN_SCRIPT_FILE>
   ```
   This starts a serial simulation, running on a single CPU core. That is a good way to verify whether your run script works as expected.
   If this is the case, you can speed up subsequent simulations by using more CPU cores, for instance,
   ```
   mpiexec -n 8 python <RUN_SCRIPT_FILE>
   ```
   Here, `-n 8` specifies that 8 CPU cores are to be used. You can customize the number of cores for the system you are running on.

## About this TMM implementation

A framework to use the TMM method has been developed by Khatiwala and made available via [Github](https://github.com/samarkhatiwala/tmm). This implementation of TMM is written in C and uses [PETSc](https://petsc.org) both to provide program infrastructure and efficient matrix-vector operations. Biogeochemical models are coupled to the system by writing hooks into the TMM framework. The resulting code - framework and hooks (and PETSc) are then compiled into an executable. The consequence is that for each biogeochemical model you might want to explore you'll have to create a new executable. Furthermore, coupling of different biogeochemical models will require yet additional work as these coupled models require yet another set of hooks to be compiled with the framework to provide a new executable.

### TMM in the FABM Offline Simulator

In the EU project [OceanICU](https://ocean-icu.eu/) (Grant No.101083922) Bolding & Bruggeman is coupling [FABM](https://fabm.net) to TMM. FABM being designed to be configurable at runtime and not at compile time does not fit 100% into the design of Khatiwala's implementation of TMM. 

Instead of adjusting too many design criteria on the FABM and TMM side we decided to re-implement the concepts of TMM but in a completely new code base that only borrow the concepts from the original implementation - i.e. the basic matrix vector operations are the same but the entire infrastructure of the program is different. Among the key design criterias in the new implementation are 1) we do not target a compiled program instead the core functionality is wrapped in Python modules and configuration is done in a simple python script, 2) we don't use Petsc but - for now - go with standard Python packages like, numpy, scipy and netcdf4, 3) domain configuration and handling of the transport matrices uses the 'raw' downloadable configurations provided on the link given above. This implies that there are non intermediate steps to be done when a given setup is downloaded it is ready to use - and finally but not least 5) we use the Python interface to FABM allowing for runtime configuration of the biogeochemical model.

Even with the reduced amount of computer resources being the main goal of TMM - computational speed might still be an issue. PETSc is built around [MPI](https://en.wikipedia.org/wiki/Message_Passing_Interface) and communication between processes are hidden. In our implementation, communication is explicit and done via the Python package [mpi4py](https://mpi4py.readthedocs.io/en/stable/mpi4py.html). Domain decomposition, gathering and scattering of state variables and matrices are done as part of the overall  configuration and the user only has to provide the number of processes to use via the standard ```mpiexec -np N .....``` method.

TMM in FABM-OS is not designed to replace the original Khatiwala implementation. It aims to provide the most-commonly-used subset of TMM functionality, in a package that is very easy to install, configure and use. Crucially, it allows [any biogeochemical model that is already in FABM](https://github.com/fabm-model/fabm/wiki/Biogeochemical-models-in-FABM) to be used with the TMM, and it supports Windows, Mac and Linux.

## Anatomy of a run script

The configuration of a setup is done in a single python script.

Below an example fully configured run script is split up in its logical parts.

We first initialize the Python run script by importing necessary Python modules (both standard and TMM-specific) and setting the FABM configuration:

```Python
import cftime

import fabmos.transport.tmm
import fabmos

# FABM: a single passive tracer
# Here we provide the configuration inline, as a Python dictionary.
# Alternatively, FABM_CONFIG can be the full path to a FABM yaml file (typically, fabm.yaml).
FABM_CONFIG = dict(
    instances=dict(
        tracer=dict(
            model="bb/passive",
        ),
    )
)
```

The next part initializes the TMM components. Only two components are needed: the domain (`domain`) and the simulator (`sim`):

```Python
domain = fabmos.transport.tmm.create_domain(".")

# NB the calendar argument has to match that of the original circulation model.
# For options, see https://cfconventions.org/cf-conventions/cf-conventions.html#calendar
sim = fabmos.transport.tmm.Simulator(
    domain,
    calendar="360_day",
    fabm_config=FABM_CONFIG,
)
```

The third part is sets up a single output file and adds selected variables:

```Python
out = sim.output_manager.add_netcdf_file(
    "output.nc", interval=1, interval_units=fabmos.TimeUnit.MONTHS
)

out.request("temp", "salt", "ice", "wind", *sim.fabm.default_outputs, time_average=True)
```

Finally, we start a simulation covering the year 2000 with a timestep of 12 hours:

```Python
start = cftime.datetime(2000, 1, 1, calendar=sim.calendar)
stop = cftime.datetime(2001, 1, 1, calendar=sim.calendar)
sim.start(start, timestep=12 * 3600)
while sim.time < stop:
    sim.advance()
sim.finish()
```




