# Analysis without baseline correction

Epochs always have a baseline time window in their specification. However, whether this window is used or not depends on the test parameters: for example, most source space analyses can be performed without baseline correction by specifying `sns_baseline=False` in the relevant `MneExperiment` method. The baseline is always used for computation of the sensor noise covariance matrix, so a reasonable baseline should be set for the `cov` epoch.
