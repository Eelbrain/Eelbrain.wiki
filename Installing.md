[![Anaconda-Server Badge](https://anaconda.org/christianbrodbeck/eelbrain/badges/version.svg)](https://anaconda.org/christianbrodbeck/eelbrain)
[![Anaconda-Server Badge](https://anaconda.org/christianbrodbeck/eelbrain/badges/platforms.svg)](https://anaconda.org/christianbrodbeck/eelbrain)

# Contents  
1) [Installing the release version](#release)
2) [Updating](#update)
3) [Installing a pre-release](#pre-release)  
4) [Installing the development version](#dev)  

The recommended way to use Eelbrain is with Continuum Analytics' [Anaconda](https://www.anaconda.com/download), using a dedicated [Conda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html). When downloading [Anaconda](https://www.anaconda.com/download), the 3.x version is preferable but not necessary.


<a name="release"/>

# Installing the release version

This will create a `conda` environment with all the necessary components installed.

:exclamation: Windows users: see [[Trouble-shooting#vtk-not-found]]


## Through a command-line

The following line will generate an environment with the latest version:

```bash
$ conda create -n eelbrain -c conda-forge -c defaults -c christianbrodbeck eelbrain
```

To install a specific version, modify the last `eelbrain` in the line above to, for example, `eelbrain=0.28`.

To use this environment, activate it with 

```bash
$ conda activate eelbrain
(eelbrain) $ 
```

The leading `(eelbrain)` in the second prompt indicates that the environment is now active.


## Through Anaconda Navigator

The Anaconda Navigator comes with the Anaconda Python distribution and provides a GUI for managing environments.

- On the left, click `Environments`
- At the top, click `Channels` (this has to be done only once)

  - Click `Add`
  - Type `conda-forge` and hit enter
  - Type `christianbrodbeck` and hit enter
  - Click `Update channels`
  
- At the bottom left, click `Create`

  - Give the environment a name (e.g. `eelbrain`)
  - Below select Python `3.6`
  - Click `Create`

- Now, select the drop-down menu at the top that currently says `installed` and select `Not installed`
- You might have to click `Update index...` to the left
- In the `Search Packages` box type `eelbrain`
- Click the check-box to the left of the package that appears
- Click `Apply` at the bottom
- When the `Install packages` dialog appears, click `Apply` again

In order to use the environment:

- Select the `Home` tab on the left
- In the top left drop-down menu select the environment
- Launch the preferred Application (e.g. VS Code)


## Optional extensions

* Eelbrain provides functions to interface with R if [rpy2](http://rpy.sourceforge.net) is installed.
* A working [LaTeX](http://www.latex-project.org/) installation enables exporting tables as pdf.


<a name="update"/>

# Updating

To update Eelbrain in an existing environment, run

```bash
$ conda install -c christianbrodbeck eelbrain
```

Or for installing a specific version:

```bash
$ conda install -c christianbrodbeck eelbrain=0.29
```

To also update dependencies, which might sometimes be necessary, include the `conda-forge` channel:

```bash
$ conda install -c christianbrodbeck -c conda-forge eelbrain=0.29
```


<a name="pre-release"/>

# Pre-release versions

Pre-release versions can be installed using the `dev` [conda label](https://docs.anaconda.com/anaconda-cloud/glossary/#cloud-glossary-label), i.e.

```bash
$ conda install -c christianbrodbeck/label/dev eelbrain
```

Or for a specific version:

```bash
$ conda install -c christianbrodbeck/label/dev eelbrain=0.29b1
```


<a name="dev"/> 

# Development version from GitHub

## MacOS

After cloning the repository from GitHub (and changing into its root folder), generate the development environment with 

```bash
$ conda env create --file=env-dev.yml
```

Activate the environment, then install Eelbrain into it with

```bash
$ pip install -e .
```

Finally, fix the `$ eelbrain` command to use the framework build of Python

```bash
$ ./fix-bin
```