The recommended way to use Eelbrain is with Continuum Analytics' [Anaconda](https://www.anaconda.com/download), using a dedicated [Conda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html).

# Stable version

Eelbrain 0.28 with Python 3 environment from `conda-forge` (semi-stable):

`$ conda create -n eelbrain -c conda-forge -c defaults -c christianbrodbeck eelbrain "vtk>8.1.0"`

Eelbrain 0.27 with Python 2:

`$ conda create -n eelbrain -c defaults -c conda-forge -c christianbrodbeck eelbrain`


## Optional extensions

* Eelbrain provides functions to interface with R if [rpy2](http://rpy.sourceforge.net) is installed.
* A working [LaTeX](http://www.latex-project.org/) installation enables exporting tables as pdf.


# Development version

## MacOS

After cloning the repository (and changing into its root folder), generate the development environment with 

`$ conda env create --file=env-dev.yml`

Then, install Eelbrain into this environment with

`$ pip install -e .`

Finally, fix the `$ eelbrain` command to use the framework build of Python

`$ ./fix-bin`