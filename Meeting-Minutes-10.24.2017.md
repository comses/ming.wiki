## Dockerize dssat-csm and hydrology model and connect them via some workflow supervisor process

- Standard dssat input model takes a specifically formatted file as input 
- Directly BMI-ing dssat code would require fortran expertise, Eric made a good suggestion to create a BMI wrapper around the dssat executable that can parse dssat output and emits dssat input
- supervisor should write all intermediate results into some persistent data store organized appropriately
- figure out how to make sense of the outputs
- first cut, select sample points that provide some variation (high dry, low wet, etc.)
- dssat parameterizations: solar insulation

## initial charter group for OMF