**WARNING: this page describes a pre-release (beta) version of TMM. Functionality, names of executables and APIs, and the arguments they take can all still change before the final public release. Furthermore, the Wiki content is still only in a rough form**


### Introduction

The Transport Matrix Method was developed by Samar Khatiwala and co-authors see [Khatiwala et. al (2005)](https://www.sciencedirect.com/science/article/abs/pii/S1463500304000307?via%3Dihub) and [Khatiwala (2007)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2007GB002923). The objective of the method was to reduce the time consuming advection/diffusion step inherent in coupled GCM's with bio-geochemistry, to allow for longer simulation times (e.g. to reach equilibrium state) and/or parameter estimations by running many simulations without requiring excessive computational resources.

The theory behind TMM is described in the above papers and the take-home message for using the method is that the advection/diffusion step in a normal coupled model can be substituted bye a (sparse-)matrix vector product. The key for an efficient method is that the matrix is - very - sparse and the availability of efficient matrix vector multiplication methods. The vector contains the mapping of the 3D domain of a given state variable. Applying the matrix vector multiplication for each of the state variables in the bio-geochemical model in sequence updates the variables to be ready for integrating the bio-geochemical processes. 

Once the TMM's have been calculated for a given GCM,  in a given spatial resolution, the GCM is not used anymore. A number of [TMM configurations](http://kelvin.earth.ox.ac.uk/spk/Research/TMM/TransportMatrixConfigs/) have been made available for download.

A framework to use the TMM method has been developed by Khatiwala and made available via [Github](https://github.com/samarkhatiwala/tmm). This implementation of TMM is written in C and uses [Petsc](https://petsc.org/release/) both to provide program infrastructure and efficient matrix vector operations. Bio-geochemical models are coupled to the system by writing hooks into the TMM framework. The resulting code - framework and hooks (and Petsc) are then compiled into an executable. The consequence is that for each bio-geochemical model you might want to explore you'll have to create a new executable. Furthermore, coupling of different bio-geochemical models will require yet additional work as these coupled models require yet another set of hooks to be compiled with the framework to provide a new executable.

In the EU project [OceanICU](https://ocean-icu.eu/) (Grant No.101083922) Bolding & Bruggeman has a task to couple [FABM](https://github.com/fabm-model/fabm/wiki) to TMM. FABM being designed to be configurable at runtime and not at compile time does not fit 100% into the design of Khatiwala's implementation of TMM. 

Instead of adjusting too many design criteria on the FABM and TMM side we decided to re-implement the concepts of TMM but in a completely new code base that only borrow the concepts from the original implementation - i.e. the basic matrix vector operations are the same but the entire infrastructure of the program is different. Among the key design criterias in the new implementation are 1) we do not target a compiled program instead the core functionality is wrapped in Python modules and configuration is done in a simple python script, 2) we don't use Petsc but - for now - go with standard Python packages like, numpy, scipy and netcdf4, 3) domain configuration and handling of the transport matrices uses the 'raw' downloadable configurations provided on the link given above. This implies that there are non intermediate steps to be done when a given setup is downloaded it is ready to use - and finally but not least 5) we use the Python interface to FABM allowing for runtime configuration of the bio-geochemical model.

Even with the reduced amount of computer resources being the main goal of TMM - computational speed might still be an issue. Petsc is build around [MPI](https://en.wikipedia.org/wiki/Message_Passing_Interface) and communication between processes are hidden. In our implementation the communications are explicit and done via the Python package [mpi4python](https://mpi4py.readthedocs.io/en/stable/mpi4py.html). Domain decomposition, gathering and scathering of state variables and matrices are done as part of the overall  configuration and the user only has to provide the number of processes to use via the standard ```mpiexec -np N .....``` method.

The present implementation shall not be seen as a competitor to the original implementation but merely as a supplement providing a likely easier path the TMM - and allowing for runtime configuration of bio-geochemistry

### Installing

The installation is described on the Wiki frontpage.

### Using TMM for Python

The configuration of a setup is as mentioned above done in a single python script.

Below an example fully configured run script is split up in its logical parts.

The first part is the initialization of the Python run-script - i.e. importing necessary Python modules both standard and TMM specific, setting a setup configuration folder and the associated calendar and the FABM configuration (will in most cases be ```fabm.yaml```).

```Python
import cftime
import os

import fabmos.transport.tmm
import fabmos

root = "."
calendar = "360_day"

# FABM: a single passive tracer
FABM_CONFIG = dict(
    instances=dict(
        tracer=dict(
            model="bb/passive",
        ),
    )
)
```


The second part initializes the TMM components. Only three modules are needed - the ```domain``` as specified in ```grid.mat```, the ```Simulator``` and the output-manager.

```Python
domain = fabmos.transport.tmm.create_domain(os.path.join(root, "grid.mat"))

sim = fabmos.transport.tmm.Simulator(
    domain,
    calendar=calendar,
    fabm_config=FABM_CONFIG,
)

out = sim.output_manager.add_netcdf_file(
    "output.nc", interval=1, interval_units=fabmos.TimeUnit.MONTHS
)
```

The third part is the output specification and the time-integration.
```Python
out.request("temp", "salt", "ice", "wind", *sim.fabm.default_outputs, time_average=True)

sim.start(cftime.datetime(2000, 1, 1, calendar=calendar), 12 * 3600.0, nstep_transport=1)
while sim.time < cftime.datetime(2001, 1, 1, calendar=calendar):
    sim.advance()
sim.finish()
```

With this python script in place changing folder to where the download TMM configuration is un-packed e.g. ```cd /data/kb/OceanICU/MITgcm_2.8deg```the following command will run the TMM simulation on 10 processors and create a ```output.nc``` with monthly averaged state variables.

```Bash
mpiexec -np 10 python <FABMOS_DIR>/examples/tmm_MITgcm_2.8deg_tracer.py
```


