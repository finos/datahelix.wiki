# MVP - Milestone 1
![](https://github.com/ScottLogic/data-engineering-generator/blob/master/wikiimages/DEG%20Overview%20MVP.png)

## As an analyst I want to specify that a data field ...
* .. must be convertible to a number that is less than a constant.
* .. must be convertible to a number that is greater than a constant.
* .. must be under a certain length.
* .. must be over a certain length.
* .. must be convertible to a specific number.
* .. must be convertible to a number.
* .. must be populated.
* .. constraint may vary depending on constraints applied to a different field.
* .. must meet at least one of a set of constraints.
* .. must meet multiple simultaneous constraints.
* .. value is within a set of values.
* .. matches or does not match a regex.

## As an analyst I want to be able to generate …
* .. data from a profile.
* .. data which violates each constraint and describes those violations.
* .. test cases for a profile from a CLI