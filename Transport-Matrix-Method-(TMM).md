### Introduction

ref to Samar

### Installing



### Using TMM for Python



After the different components have been initialized TMM is ready for the time integration. This requires setting a start time and
defining a loop that continues until the staop time.

```Python
fmt = "%Y-%m-%d %H:%M:%S"
sim.start(
    cftime.datetime.strptime(args.start_time, fmt, calendar=args.calendar),
    12 * 3600.0,
    nstep_transport=1,
)

while sim.time < cftime.datetime.strptime(args.stop_time, fmt, calendar=args.calendar):
    sim.advance()
sim.finish()
```

```Bash
mpiexec -np 10 python tmm_tracer.py /data/kb/OceanICU/MITgcm_2.8deg/ --matrix 5
```