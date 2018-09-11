# Stable version

Eelbrain 0.28 with Python 3 environment from `conda-forge` (semi-stable):

`$ conda create -n eelbrain -c conda-forge -c defaults -c christianbrodbeck eelbrain "vtk>8.1.0"`

Eelbrain 0.27 with Python 2:

`$ conda create -n eelbrain -c defaults -c conda-forge -c christianbrodbeck eelbrain`


# Development version

## MacOS

After cloning the repository (and changing into its root folder), generate the development environment with 

`$ conda env create --file=env-dev.yml`

Then, install Eelbrain into this environment with

`$ pip install -e .`

Finally, fix the `$ eelbrain` command to use the framework build of Python

`$ ./fix-bin`