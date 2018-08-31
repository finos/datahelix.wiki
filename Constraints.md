# Compositional constraints

Profile rules are expressed in a recursive grammar with the following operators, each defined as a constraint that operates over other constraints:

* `NOT(X)` (hereafter denoted as `¬X`) is satisfied if `X` is not satisfied
* `OR([...])` is satisfied if any members of `[...]` are satisfied
* `AND([...])` is satisfied if all members of `[...]` are satisfied
* `IF(X, Y)` is satisfied if `X` and `Y` are satisfied, or if `¬X` is satisfied
* `IFELSE(X, Y, Z)` is satisfied if `X` and `Y` are satisfied, or if `¬X` and `Z` are satisfied

Potential future constraints:

* `IFF(X, Y)` is satisfied if `X` and `Y` are satisfied, or if `¬X` and `¬Y` are satisfied

# Atomic constraints

An **atomic** constraint is defined as either:

* A constraint that is not any of the above-listed grammatical constraints - eg, `EQUALS(idField, 3)` or `ISNULL(priceField)`
* Any negation of the preceding definition - eg `¬ISNULL(priceField, 3)`
