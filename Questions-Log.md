
## 6 How are contradicting constraints for a different type handled? **ANSWERED**

If a profile contains a set of strings but tries to also use a numeric field constraint (such as `greaterThan`) how should that be handled?

> Scenario: Running a 'inSet' request alongside a greaterThan constraint should fail with an error message
>      Given there is a field foo
>        And foo is in set:
>        | "Test"  |
>        | "test"  |
>        | "Testt" |
>        | "Test7" |
>        And foo is greater than 1

This example is a soft contradiction where one of the constraints cannot act upon the data within that field.
- Do we generate an error message?
- It's not a syntax error so it's not a profile is invalid.
- Do we say that it just produces nothing?
- Do we ignore it?

**Answer:**
For these scenarios we ignore the constraints that cannot impact data from the set. Constraints should impact their data type only and therefore not be applied to other data types.

From the above scenario all data from the set would be produced as they are string values and not impacted by numeric constraints.
