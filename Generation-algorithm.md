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

One process involved in this is **constraint normalisation**. We transform constraints by applying a number of logical equivalences. Each equivalence consumes one constraint and outputs a set of replacement constraints.

* `¬¬X` => `[ X ]`
* `AND(X, Y)` => `[ X, Y ]`
* `¬OR(X, Y, ...)` => `[ ¬X, ¬Y, ... ]`
* `¬AND(X, Y, ...)` => `[ OR(¬X, ¬Y, ...) ]`
* `¬IF(X, Y)` => `[ X, ¬Y ]`
* `¬IFELSE(X, Y, Z)` => `[ OR(AND(X, ¬Y), AND(¬X, ¬Z)) ]`

We can convert a set of constraints to a Constraint Node as follows:

1. Normalise the set of constraints
2. Take each constraint in sequence:
    * If the constraint is atomic, add it to the Constraint Node
    * If the constraint is an `OR`, add a Decision Node. Convert the operands of the OR into Constraint Nodes
    * If the constraint is an `IF(X, Y)`, add a Decision Node with two Constraint Nodes. One is converted from `AND(X, Y)`, the other from `¬X`
    * If the constraint is an `IFELSE(X, Y, Z)`, add a Decision Node with two Constraint Nodes. One is converted from `AND(X, Y)`, the other from `AND(¬X, Z)`

As a post-processing step, we apply **Constraint Node simplification**:

* If a Decision Node `D` contains a Constraint Node `C` with no constraints and a single Decision Node `E`, `E`'s Constraint Nodes can be added to `D` and `C` removed. This collapses the result of converting constraints like `OR(X, OR(Y, Z))`

# Databags

A **databag** is an immutable mapping from fields to outputs, where outputs are a pairing of a *value* and *formatting information* (eg, a date formatting string or a number of decimal places). Different output targets (eg, CSV, JSON, XLS, DB) can interpret that pairing in different ways.

Databags can be merged, but merging two databags fails if they have any keys in common.

Much of the generation algorithm revolves around streams of databags, and operations that can be applied over them, such as:

* A memoizing decorator that records values being output so they can be replayed inexpensively
* A filtering decorator that prevents repeated values being output
* A merger that takes multiple streams and applies one of the available [combination strategies]
* A concatenator that takes multiple streams and outputs all the members of each.