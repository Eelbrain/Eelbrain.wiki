Follow these steps to use the `MneExperiment` pipeline:

1. Generate the `root` folder for your experiment. Inside, generate two folders: `meg` and `mri`.
2. Convert data to *.fif files (see [[KIT-to-FIFF-Conversion]]), saving the files using the following path template: `{root}/meg/{subject}/{subject}_{session}-raw.fif`.
3. Follow the [Step by step guide](https://eelbrain.readthedocs.io/en/r-0.28/experiment.html#step-by-step) for setting up the Experiment class.