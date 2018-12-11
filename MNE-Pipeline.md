# Get started

Follow these steps to use the `MneExperiment` pipeline:

1. Generate the `root` folder for your experiment. Inside, generate two folders: `meg` and `mri`.
2. Convert data to *.fif files (see [[KIT-to-FIFF-Conversion]]), saving the files using the following path template: `{root}/meg/{subject}/{subject}_{session}-raw.fif`.
3. Generate structural brain models for source space analysis:

   - With a structural MRI available: [[Coregistration: Structural MRI]]
   - Using a template brain: [[Coregistration: Template Brain]]

4. Follow the [Step by step guide](https://eelbrain.readthedocs.io/en/stable/experiment.html#step-by-step) for setting up the Experiment class.

Some specific [[MneExperiment analysis options]]

# Implementation details

- [[MneExperiment Epochs]]
- [[Cache Folder]] where `MneExperiment` stores intermediate files