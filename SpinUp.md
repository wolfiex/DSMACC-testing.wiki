If you wish to spin up a model to a set number of observations this is possible through using the spinup variable within the initial conditions. 

Firstly a model will be constrained to a diurnal as in the observations section. 

Following this the spinup variable in the initial conditions shall be set to the number of days + fraction you wish to save. 
To stop at midday on the 3rd day you would use `spinup = 3.5`.


If constant values are required for the spinup, please create a constant observation to constrain to.  