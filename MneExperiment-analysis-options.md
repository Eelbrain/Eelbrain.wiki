# Empty room covariance

- Put an empty room recording in each subject’s MEG directory, just like the other MEG files, with session name “emptyroom”. If you want to use the same empty room file for all subjects you can make links instead of copies to save space.
- Add “emptyroom” as a session to the experiment definition.
- Use the empty room covariance with `e.set(cov=‘emptyroom’)`


# Analysis without baseline correction

Epochs always have a baseline time window in their specification. However, whether this window is used or not depends on the test parameters: for example, most source space analyses can be performed without baseline correction by specifying `sns_baseline=False` in the relevant `MneExperiment` method. The baseline is always used for computation of the sensor noise covariance matrix, so a reasonable baseline should be set for the `cov` epoch.
