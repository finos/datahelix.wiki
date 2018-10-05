The validator would take a profile and a dataset and report any entries that violate any rules in the profile.

## Algorithm

Given an entry of data (eg, a row from a CSV file or database) and a profile, build the profile's decision tree as normal and then attempt to satisfy the root Constraint Node (with the normal requirements of satisfying corresponding Decision Nodes). If it can't be satisfied, the data entry is invalid.

TBD: Is satisfaction checking done relative to constraints or to fieldspecs?