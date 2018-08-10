# Emissions, Deposisions and Constraing to observation

## Emissions
For emissions, just add equations with the `EMISS -> species @ rate` format. Emiss is always constrained. 
EMISS can be changed using the FEMISS label in the initial constraints file and acts as a switch. 

## DEPOS
For deposition, just add equations with the `species -> DUMMY @ DEPOS*rate` format. DEPOS is always constrained and can be changed using the FDEPOS label in the initial constraints file and acts as a switch. 

## Constrain to observational Diurnal
Species can be constrained to observations rather than a single value. This may be used to apply timed emissions, deposition or simply to fit a model to the data until it reaches steady state. 


### NOy
Sometimes a model will not let you constrain NO and/or NO2, meaning it falls over with an integration error. Instead it is better initialising those normally and scaling the total nitrogen oxide species *TNOX variable* instead. This scales the partitioned NOY groups to 



