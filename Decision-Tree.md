# Decision Trees

**Decision Trees** contain **Constraint Nodes** and **Decision Nodes**:

* Constraint Nodes contain atomic constraints and a set of decision nodes, and are satisfied by an data entry if it satifies all atomic constraints and decision nodes.
* Decision Nodes contain Constraint Nodes, and are satisfied if at least one Constraint Node is satisfied.

Every Decision Tree is rooted by a single Constraint Node.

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

## Simplification

As a post-processing step, we apply simplification steps:

* If a Decision Node `D` contains a Constraint Node `C` with no constraints and a single Decision Node `E`, `E`'s Constraint Nodes can be added to `D` and `C` removed. This collapses the result of converting constraints like `OR(X, OR(Y, Z))`

## Optimisation

If you can identify pairs of sibling, equivalent-valency decision nodes A and B such that for each constraint node in A, there is precisely one mutually satisfiable node in B, you can collapse the decisions.

## Partitioning

The expression of a field may depend on the expression of other fields. For instance, given `X = 3 OR Y = 5`, Y _must_ be 5 if X is not 3; X and Y can be said to *co-vary*. This covariance property is transitive; if X and Y co-vary and Y and Z co-vary, then X and Z also co-vary. Given this definition, it's usually possible to divide a profile's fields into smaller groups of fields that co-vary. This process is called *partitioning*.

The motivation for partitioning is to determine which fields can vary independently of each other so that streams of values can be generated for them independently (and potentially in parallel execution threads) and then recombined by any preferred [combination strategy](Combination-strategy).