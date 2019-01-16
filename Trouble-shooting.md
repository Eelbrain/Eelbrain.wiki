- For most errors, Python prints an error message (a `traceback`) that should hint at what is wrong. If you can't figure out what it is, feel free to email me.
- Sometimes these are not outright errors but just warnings: see [[Warnings]].
- For problems that are not associated with an explicit error message, have a look at [[Problems without traceback]].


## VTK not found

Error when trying to open MNE-Python GUIs:

```
DistributionNotFound: The 'vtk' distribution was not found and is required by the application
```

On **macOS** this might be because of a bug leading to an incorrect version of VTK being installed. Check `$ conda list vtk`. If the installed version is not `8.1.1`, run the following command: `$ conda install -c conda-forge vtk=8.1.1`.

On **Windows** this might indicate that VTK has to be installed from a different source. In the system terminal (not Python), execute these two commands:

```bash
pip install pyqt5
pip install mayavi
```
