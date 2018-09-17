Turn .sqd files into .fif files which mne processes. 
1. run $ mne kit2fiff (or inside eelbrain, run $ mne.gui.kit2fiff()
2. load premarker.sqd and postmarker.sqd
  * Data is one of the sqd files that contains MEG recordings. 
  * Digitizer Head shape is .hsp file. 
  * Digitizer Fiducials is the .elp file. 
  * Channels are trigger channels (MEG160 configuration). 