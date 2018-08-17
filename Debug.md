# Debug Page
Occasionally it happens that something goes wrong with the model which is not chemistry based. Although the results up to the point of failure are saved within the hdf5 file, it occasionally serves that there may be a problem somewhere else. For this reason a series of programs have been put together. 

## Flux mismatch 

One of the eaiest unit tests would be to run the testropa.py module. This calculates the flux for a random selection using the manual method (ropa) and compares it to the flux value pulled from the model. 

## Checking the unformatted binary files from fortran.

Load `zfortranread.py` and call the readf90 function. 

```
run zfortranread.py
df = asdf(file[1]) 
df.OH.plot()
```


## Which mechanism? (provided you have named your mechanisms)

type ./model 0 0 --version 