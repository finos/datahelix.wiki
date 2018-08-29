Most of Data Generator's functionality revolves around **data profiles** which use [[constraints]] to describe the shape and content of datasets. A simple data profile would contain a list of named, typed fields. A complex one would represent logical implications between fields and multivariate statistical trends.

Profiles are persisted as JSON documents following a [[schema|Profile schema]]. They can be created by any of:

- Writing JSON profiles by hand or by some 3rd party transform process
- Deriving them by supplying some sample data to the Profiler component
- Designing them through the web front end
