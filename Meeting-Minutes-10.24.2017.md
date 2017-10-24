## Dockerize dssat-csm and hydrology model and connect them via some workflow supervisor process

- one way binding, hydrology model outputs as input into DSSAT
- Standard dssat input model takes a specifically formatted file as input 
- Directly BMI-ing dssat code would require fortran expertise, Eric made a good suggestion to create a BMI wrapper around the dssat executable that can parse dssat output and emits dssat input
- supervisor should write all intermediate results into some persistent data store organized appropriately
- figure out how to make sense of the outputs
- first cut, select sample points that provide some variation (high dry, low wet, etc.)
- dssat parameterizations: min-max temperature, water, etc for growing season (April 15 - September 15)
- what comes out of the hydrology model: water depth, discharges, total losses to infiltration, landlab raster grid, data stored in each cell at the center, at every timestep
- run hydrology model for 150 days on selected spatial inputs
- take a look at geotiff that Jerry sent out
- Allen will work with Jerry / Ricky / Cheryl to figure out dssat data inputs and outputs

## initial charter group for OMF