# About FABM-OS

FABM-OS is a Python package for simulation of aquatic biogeochemistry, built on top of the [Framework for Aquatic Biogeochemical Models (FABM)](https://fabm.net). It focuses on spatially resolved (for instance, 2D or 3D) simulation using prescribed transports (e.g., currents, diffusivities). These are typically derived from prior simulation with a hydrodynamic model.

Currently FABM-OS supports the following transport engines:

* the [Transport Matrix Method (TMM)](Transport-Matrix-Method-(TMM))

## Installation

You need:

* [cmake](https://cmake.org/)
* A Fortran compiler [that is supported by FABM](https://github.com/fabm-model/fabm/wiki/Building-and-installing#supported-compilers)
* [pygetm](https://github.com/BoldingBruggeman/getm-rewrite#installing)
* pyfabm: this can be installed from the fabmos repository directory with `pip install extern/fabm`

If you have these prerequisites, FABM-OS can be installed with

```bash
pip install .
```

To setup a FABMOS development environment please [go here](wiki/For-developers).
