# Axioms

The generator is based on a logical model that defines concepts like constraints and operators and how they interact. That logical model can be defined by the **axioms** it adopts - in other words, the logical statements that should be universally true within it. There are many reasonable axioms we could adopt, but some of these are mutually incompatible, so we are forced to choose a subset and sacrifice all others, even if we consider them individually desirable. This document aims to present a selection of options to choose from.

## Notation

- `C`: an arbitrary constraint (subscripts are used where differentiation is required - `C₁`, `C₂`, etc)
- `F`: an arbitrary field
- `D(C)`: the denotation of constraint `C` (AKA the set of outputs that can satisfy `C`)
- `T(C)`: the set of distinct types among `D(C)`
- `t(C)`: the set of types wherein `C` is restrictive (for simple cases this is the type of `C`'s operator). Eg:
  - `t(F > 3) = { numeric }`
  - `t(F matches /ab/) = { string }`
  - `t(F is null) = Ø`

## Options

### 1. `D(C ∪ ¬C) = *` <small>_(excluded middle)_</small>

eg if `F = 3 or ¬(F = 3)` then F can be anything

_Incompatible with 3, 5_

### 2. `D(C ∩ ¬C) = Ø`

eg if `F = 3 and F != 3` then F is unsatisfiable

### 3. `T(C) = T(¬C)`

eg `not(F > 3)` and `F > 3` should both yield only numeric values

_Incompatible with 1, 4_

### 4. `(D(C₁) = D(C₂)) → (D(¬C₁) = D(¬C₂))`

eg if `F is numeric and F = 3` yields the same outputs as `F = 3` then `¬(F is numeric and F = 3)` should yield the same outputs as `¬(F = 3)`

_Incompatible with 3, 5_

### 5. `T(C) = t(C)`

eg all values permitted by `F > 3` should be numeric (because `>` is numeric)

_Incompatible with 1, 4_

(What about operators that could pertain to more types in the future? Eg, could `greaterThan` be extended to strings or dates? Is there a possibility of breaking changes?)

### 6. `D(¬¬C) = D(C)`

### 7. `D(C₁ ∩ C₂) ⊆ D(C₁)`

### 8. `D(C₁) ⊆ D(C₁ ∪ C₂)`