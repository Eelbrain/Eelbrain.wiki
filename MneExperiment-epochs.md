Help for writing epoch definitions.

# Processing sequence

Below is a list of processing steps from loading events to loading epoch data, for different types of epochs. Arrows to methods indicate `MneExperiment` methods which can be used to load data at that stage.

Primary epoch:

1. Load all events (using `e.load_events()`)
2. Apply `sel` event selection
3. discard rejected trials
4. Shift trigger position (`i_start`) by `trigger_shift` 
5. Add variables from `vars` (-> `e.load_selected_events()`)
3. Load MEG data for epochs
4. baseline correction
5. `post_baseline_trigger_shift` (-> `e.load_epochs()`)

Secondary epoch (with `base` parameter):

1. Load base events (using `e.load_selected_events()` for base epoch)
2. Apply `sel` event selection
3. Shift trigger position (`i_start`) by  `trigger_shift`
4. Add variables from `vars` (-> `e.load_selected_events()`)
3. Load MEG data for epochs
4. baseline correction
5. `post_baseline_trigger_shift` (-> `e.load_epochs()`)

Super-epoch (with `sub` parameter):

1. Load events (using `e.load_selected_events()` for each `sub`-epoch). A new variable `“epoch”` is added whith the name of the sub-epoch from which each event stems.
3. Shift trigger position (`i_start`) by  `trigger_shift`
4. Add variables from `vars` (-> `e.load_selected_events()`)
3. Load MEG data for epochs
4. baseline correction
5. `post_baseline_trigger_shift` (-> `e.load_epochs()`)
