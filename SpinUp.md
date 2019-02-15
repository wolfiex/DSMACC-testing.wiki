## There exist two ways of spinning up a model. These are both initiated using the obs argument of the model file, and through the `--obs` and `--spinup` flags. 

Both of these rely on the SPINUP variable being set in the initial conditions file. 

### --spinup : Classical Spinup
This sets a -ve obs input for the model. This means it will run for SPINUP seconds, and then re-initialise those concentrations as set in the initial conditions.

### --obs : Constraints to a diurnal.


Firstly a model will be constrained to a diurnal as in the observations section. 

Following this the spinup variable in the initial conditions shall be set to the number of days + fraction you wish to save. 
To stop at midday on the 3rd day you would use `spinup = 3.5`.


If constant values are required for the spinup, please create a constant observation to constrain to.  