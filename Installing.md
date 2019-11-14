[![Anaconda-Server Badge](https://img.shields.io/conda/vn/conda-forge/eelbrain.svg)](https://anaconda.org/conda-forge/eelbrain)
[![Anaconda-Server Badge](https://img.shields.io/conda/pn/conda-forge/eelbrain.svg)](https://anaconda.org/conda-forge/eelbrain)

# Contents  
1) [Installing the release version](#release)
2) [Updating](#update)
3) [Installing a pre-release](#pre-release)  
4) [Installing a development version](#branch)  
5) [Installing for development](#dev)  

The recommended way to use Eelbrain is with Continuum Analytics' [Anaconda](https://www.anaconda.com/download), using a dedicated [Conda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html). When downloading [Anaconda](https://www.anaconda.com/download), the 3.x version is preferable but not necessary.


<a name="release"/>

# Installing the release version

This will create a `conda` environment with all the necessary components installed.

:exclamation: See also: [[Trouble-shooting#MNE-GUI-problems]]


## Through a command-line

The following line will generate an environment with the latest version:

```bash
$ conda create -n eelbrain -c conda-forge eelbrain
```

To install a specific version, modify the last `eelbrain` in the line above to, for example, `eelbrain=0.29`.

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
$ conda update -c conda-forge eelbrain
```

Or for installing a specific version:

```bash
$ conda install -c conda-forge eelbrain=0.29
```


<a name="pre-release"/>

# Pre-release versions

Pre-release versions can be installed from the `christianbrodbeck` channel. To 
create a new environment:

```bash
$ conda create -n eelpre -c christianbrodbeck -c conda-forge eelbrain
```

To install/update into an existing environment:

```bash
$ conda install -c christianbrodbeck eelbrain
```

To install a specific version, add it to the modeule name:

```bash
$ conda install -c christianbrodbeck eelbrain=0.31a1
```


<a name="branch"/>

# A branch from GitHub

Download the environment file and create the `eeldev` conda environment:

```bash
$ curl -O https://raw.githubusercontent.com/christianbrodbeck/Eelbrain/master/env-dev.yml
$ conda env create --file=env-dev.yml
```

Activate the environment:

```bash
$ conda activate eeldev
```

Install the relevant development branch into the environment. If installing a specific branch, replace "master" with the branch name:

```bash
$ pip install https://github.com/christianbrodbeck/Eelbrain/archive/master.zip
```

> **_NOTE:_** In order for this to work on macOS, the Xcode Command Line Tools need to be installed. If they are not, the `pip install` command will fail with a long error message including `fatal error: 'stdio.h' file not found`. In order to install the Command Line Tools, run:
>    ```bash
>    $ xcode-select --install
>    ```


<a name="dev"/> 

# Git repository for development

On the [Eelbrain GitHub site](https://github.com/christianbrodbeck/Eelbrain), create a fork of Eelbrain by clicking the `Fork` button. Clone your fork to your local computer (execute this command from the directory in which you want the Eelbrain source folder to be located):

```bash
$ git clone https://github.com/<username>/Eelbrain.git
```

Changing into the new `Eelbrain` folder and generate the development environment:

```bash
$ cd Eelbrain
$ conda env create --file=env-dev.yml
```

Activate the environment, then install Eelbrain into it with

```bash
$ conda activate eeldev
$ pip install -e .
```

MacOS only: patch the `$ eelbrain` command to use the framework build of Python

```bash
$ ./fix-bin
```

Tests that involve GUIs also need to be run with a framework build; in order to do that, also patch `pytest` with

```bash
$ ./fix-bin pytest
```