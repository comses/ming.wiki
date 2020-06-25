## 06.25.2020
- Use WRF to generate data that feeds into DSSAT, feedback between DSSAT and hydrology is that it pulls water off the surface which affects overland flow to adjacent cells
- negotiation between dssat and hydrology model
- in season forecasting for DSSAT would be desirable
- low hanging fruit: infiltration, daily two way communication
- figure out how we want the models to communicate: moving beyond file based data interchange to something like the BMI `set_value / get_value / update model` 
- https://pymt.readthedocs.io/en/latest/
- @cpritcha to identify next steps and work out initial requirements specification for this effort
- CSDMS: figure out if overland flow is still the best choice for the hydrology model
- start with simple DSSAT development model https://dssat.net/development/model-development/ https://github.com/DSSAT/SimpleCrop

## 10.24.2017
### Dockerize dssat-csm and hydrology model and connect them via some workflow supervisor process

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