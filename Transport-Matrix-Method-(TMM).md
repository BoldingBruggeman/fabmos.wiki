### Introduction

ref to Samar

[Samar (2005)](https://www.sciencedirect.com/science/article/abs/pii/S1463500304000307?via%3Dihub) and [Samar (2007)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2007GB002923)

[TMM configurations](http://kelvin.earth.ox.ac.uk/spk/Research/TMM/TransportMatrixConfigs/)

### Installing



### Using TMM for Python

```Python
import cftime
import os
import glob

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

```Python
domain = fabmos.transport.tmm.create_domain(os.path.join(root, "grid.mat"))

matrix_files = sorted(
    glob.glob(os.path.join(root, "Matrix5/TMs/matrix_nocorrection_??.mat"))
)
matrix_times = fabmos.transport.tmm.climatology_times(calendar=calendar)
sim = fabmos.transport.tmm.Simulator(
    domain,
    matrix_files=matrix_files,
    matrix_times=matrix_times,
    fabm_config=FABM_CONFIG,
)
```



After the different components have been initialized TMM is ready for the time integration. This requires setting a start time and
defining a loop that continues until the stop time.
```Python
out = sim.output_manager.add_netcdf_file(
    "output.nc", interval=1, interval_units=fabmos.TimeUnit.MONTHS
)
out.request("temp", "salt", "ice", "wind", *sim.fabm.default_outputs, time_average=True)

sim.start(cftime.datetime(2000, 1, 1, calendar=calendar), 12 * 3600.0, nstep_transport=1)
while sim.time < cftime.datetime(2001, 1, 1, calendar=calendar):
    sim.advance()
sim.finish()
```

```Bash
mpiexec -np 10 python tmm_tracer.py /data/kb/OceanICU/MITgcm_2.8deg/ --matrix 5
```