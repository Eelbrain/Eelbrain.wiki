[![Anaconda-Server Badge](https://anaconda.org/christianbrodbeck/eelbrain/badges/version.svg)](https://anaconda.org/christianbrodbeck/eelbrain)
[![Anaconda-Server Badge](https://anaconda.org/christianbrodbeck/eelbrain/badges/platforms.svg)](https://anaconda.org/christianbrodbeck/eelbrain)

The recommended way to use Eelbrain is with Continuum Analytics' [Anaconda](https://www.anaconda.com/download), using a dedicated [Conda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html).

# Stable version

## Through a command-line

```bash
$ conda create -n eelbrain -c conda-forge -c defaults -c christianbrodbeck eelbrain "vtk>8.1.0"
```


## Windows

On **Windows** only, I had to install `pyqy5` and `mayavi` with `pip` to get the mne-python GUIs to work:

```
pip install pyqt5
pip install mayavi
```

## Optional extensions

* Eelbrain provides functions to interface with R if [rpy2](http://rpy.sourceforge.net) is installed.
* A working [LaTeX](http://www.latex-project.org/) installation enables exporting tables as pdf.


# Development version

## MacOS

After cloning the repository (and changing into its root folder), generate the development environment with 

```bash
$ conda env create --file=env-dev.yml
```

Then, install Eelbrain into this environment with

```bash
$ pip install -e .
```

Finally, fix the `$ eelbrain` command to use the framework build of Python

```bash
$ ./fix-bin
```
