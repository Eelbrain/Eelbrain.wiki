The coregistration utility is part of MNE-Python. It can be started from a bash terminal (Linux) with:

```bash
$ mne coreg
```

Or from a Python session (Windows and Linux):

```python
>>> import mne
>>> mne.gui.coregistration()
```

The GUI should look like this:

![Coregistration GUI Overview](pictures/coreg-1.png)

Sections:

## 1. MRI source

In the top field, specify the directory that contains the brain models. This is probably `your_experiment/mri`. After that, the existing brain models should appear in the dropdown menu below. If the `fsaverage` brain does not exist yet, create it with the corresponding button below the menu. After selecting `fsaverage` in the drop-down menu, the `fsaverage` head should appear in the GUI as below. If it does not appear, you might need to restart the GUI, and possibly specify the subjects-directory as command-line argument (`$ mne coreg -d experiment_root/mri`).

![Coregistration GUI with fsaverage](pictures/coreg-fsa-1.png)


## 2. Digitization source

This panel is for selecting the head shape associated with the MEG recording. Click the folder icon and find a `*-raw.fif` file for the subject for which you want to generate a brain. If several `*-raw.fif` files were acquired in a single visit, they can be treated interchangeably, as long as the same head shape is embedded in them.

## 3. Scaling

In the drop-down menu, select how to scale the brain (`Uniform`: scale the MRI uniformly along all axes; `3-axis`: estimate a separate scaling parameter for each axis). Open the fitting options (number 5) to adjust the settings (e.g. like below). These options will stay as long as the GUI is open, but they will reset once you close and re-open the GUI.

![Coregistration fitting options](pictures/coreg-fsa-options.png)

Click `Fit Fid.` to compute an approximate fit using the fiducial points (the colorful balls). Then, click `Fit (ICP)` to fin-tune the fit. If necessary you can do manual adjustment using the fields in panels 3 and 4. The `Fit` buttons in panel 4 will estimate rotation and translation without changing the scaling factor.

## 6. Save

You might have to scroll down to see the whole panel. Among the three check-boxes, none should be checked. Click `Save...` to save the brain model and `*-trans.fif` file with the default names. You can then use the bottom right :leftwards_arrow_with_hook: button to reset the GUI and start with the next subject.
