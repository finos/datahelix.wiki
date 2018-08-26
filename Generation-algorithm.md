# Constraint Grammar

Profile rules are expressed in a recursive grammar with the following operators, each defined as a constraint that operates over other constraints:

* `NOT(X)` (hereafter denoted as ¬X) is satisfied if X is not satisfied
* `OR([...])` is satisfied if any members of [...] are satisfied
* `AND([...])` is satisfied if all members of [...] are satisfied
* `IF(X, Y)` is satisfied if X and Y are satisfied, or if ¬X is satisfied
* `IFELSE(X, Y, Z)` is satisfied if X and Y are satisfied, or if ¬X and Z are satisfied

An **atomic** constraint is defined as either:

* A constraint that is not any of the above-listed grammatical constraints - eg, `EQUALS(idField, 3)` or `ISNULL(priceField)`
* Any negation of the preceding definition - eg `¬ISNULL(priceField, 3)`

# Decision Tree

**Decision Trees** contain **Constraint Nodes** and **Decision Nodes**:

* Constraint Nodes contain atomic constraints and a set of decision nodes, and are satisfied by an data entry if it satifies all atomic constraints and decision nodes.
* Decision Nodes contain Constraint Nodes, and are satisfied if at least one Constraint Node is satisfied.

Every **Decision Tree** is rooted by a single Constraint Node.

## Derivation

Given a set of input constraints, we can build an equivalent Decision Tree.

First, we normalise the input constraints by applying a number of logical equivalences. Each equivalence consumes one constraint and outputs a set of replacement constraints.

* `¬¬X` => `[ X ]`
* `AND(X, Y)` => `[ X, Y ]`
* `¬OR(X, Y, ...)` => `[ ¬X, ¬Y, ... ]`
* `¬AND(X, Y, ...)` => `[ OR(¬X, ¬Y, ...) ]`