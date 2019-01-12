- For most errors, Python prints an error message (a `traceback`) that should hint at what is wrong. If you can't figure out what it is, feel free to email me.
- Sometimes these are not outright errors but just warnings: see [[Warnings]].
- For problems that are not associated with an explicit error message, have a look at [[Problems without traceback]].


## VTK not found

Error when trying to open MNE-Python GUIs:

```python
DistributionNotFound: The 'vtk' distribution was not found and is required by the application
```

On **Windows** this might indicate that VTK has to be installed from a different source. In the system terminal (not Python), execute these two commands:

```bash
pip install pyqt5
pip install mayavi
```
