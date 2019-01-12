## Python/Eelbrain Freezes

* Python can get very sluggish and seemingly freeze when it consumes a lot of memory. 
* In some cases, Python freezes when an Eelbrain plot/GUI function is called for the first time after `matplotlib.pyplot` has been imported. To fix this, move the `matplotlib.pyplot` import after the first Eelbrain plot/GUI function call.