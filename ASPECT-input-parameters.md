## Parameters in section `Postprocess/Particles/Phase composition`

Parameter name: Model name
Value: compute profile
Default: compute profile
Description: Select one of the following models:
‘ascii data’: A model in which the adiabatic profile is read from a file that describes the reference state.
Note the required format of the input data: The first lines may contain any number of comments if
they begin with ‘#’, but one of these lines needs to contain the number of points in the reference state
as for example ‘# POINTS: 3’. Following the comment lines there has to be a single line containing
the names of all data columns, s