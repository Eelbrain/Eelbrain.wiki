- For most errors, Python prints an error message (a `traceback`) that should hint at what is wrong. If you can't figure out what it is, feel free to email me.
- Sometimes these are not outright errors but just warnings: see [[Warnings]].
- For problems that are not associated with an explicit error message, have a look at [[Problems without traceback]].


# MNE GUI problems

The MNE GUIs (`mne coreg` and `mne kit2fiff`) are particularly vulnerable to dependency conflicts. This section describes some common errors when trying to open MNE-Python GUIs.


## PyFace error

```
RuntimeError: No pyface.toolkits plugin could be loaded for qt4
```

**MacOS**:

 - Install `pyqt5` with `pip`: `$ pip install pyqt5 vtk mayavi`
 - Then tell the GUIs to use it: `$ export QT_API=pyqt5`
 - The latter line has to be re-run whenever a new terminal is opened. It might be useful to add it to the `bash_profile`.


## Function involving brain plots freezes/PyThreadState_Get error

If a function involving mayavi brain plots freezes or crashes with the following error:

```
Fatal Python error: PyThreadState_Get: no current thread
```

Try reinstalling VTK with `$ pip install vtk`.


## VTK missing

```
DistributionNotFound: The 'vtk' distribution was not found and is required by the application
```

This might be because of a bug leading to an incorrect version of VTK being installed. Check `$ conda list vtk`. If the installed version is not `8.1.1`, run the following command: 

```
$ conda install -c conda-forge vtk=8.1.1
```

If VTK `8.1.1` is installed and the error persists, VTK has to be installed from a different source. Install it from `pip` with:
 
 ```
 $ pip install vtk
```

<!---
This worked on macOS 01/31/2019; the following might be necessary on Windows
--->

If there are still problems, also re-install QT and Mayavi: 

```
$ pip install pyqt5 mayavi
```


## Black image

When the PyQT5 backend can't be initialized, the rendered image in the middle of the GUI stays black. This can probably be solved by installing `pyqt5` with pip: 

```
$ pip install pyqt5 mayavi
```


# Notebooks

## Brain plots broken

When brain plots look like static, this can sometimes be solved by installing `pyqt5` with pip: 

```
$ pip install pyqt5
```
