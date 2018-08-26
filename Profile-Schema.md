Most of Data Generator's functionality revolves around **data profiles** which describe the shape and content of datasets. A simple data profile would contain a list of named, typed fields. A complex one would represent logical implications between fields and multivariate statistical trends.

Profiles can be created by any of:
- Writing JSON profiles by hand or by some 3rd party transform process
- Deriving them by supplying some sample data to the Profiler component
- Designing them through the web front end

## [[Version 3]] - Current
Designed for the generator. Separates constraints from fields and gives more flexibility for complex constraints. Will be extended to allow modelling of data trends.

## Version 2 - Deprecated
Designed for, and only supported by, web front end.

## Version 1 - Deprecated
Designed for the initial profiler requirements, no longer required.