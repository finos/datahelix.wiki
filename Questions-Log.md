## 1 "For multiple fields (or if statements) where fields are set to "is not null" what happens when field data constraints result in a contradiction? ANSWERED

In scenarios where conflicting constraints used across a field resulting in no line being generated, how are these managed for tables or if statements where the other fields generate data?

```
Foo is in set [1,2,3,4]
Foo is equal to "X"
Foo can not be null
Bar is in set ["a", "b", "c"]
If Bar equal to 1 then Bar equal to "a" else Bar equal to "b"
```

individually the fields work but when tied together we cannot create anything for foo (not allowed empty lines) so no lines are produced.
- Do we error?
- Do we just create nothing and loose the Bar values?"

Review as at 07/01/2018:
* Currently we would (and should) produce no rows of data
* Currently the validator wont detect errors like the above. Even if it would there would likely be many other scenarios that it would not detect.
* The process of detecting errors like above will require phases of changes to the validator; initial phases would detect simpler contradictions. The concern is that more complex contradictions would not be identified, however the user could still benefit from the detection for simpler profiles.
* The validator should be extended as described above, the task to improve the validator is #383

## 2 "How do we select interesting values from a set?

Currently in interesting generation mode we select the first two items from memory as the interesting values of a set, however is this what we want?

> As a test tool we want interesting values to be generated that exercise the system in interesting (but valid) ways:
> - Boundaries of value
> - Boundaries of lengths
> - Special or unusual Characters
> - Formatting variations

Review as at 07/01/2019
* Sets are a heterogeneous collection of values, they can be a mix of various types
* If there is a set of integer values [1, 2, 3, 4], i might expect that 1 and 4 are interesting, as they would be for numeric ranges (the lower and upper bounds would be considered interesting).
* For generating test data the above statement is valid
* Sets do not define a range, they are soup of valid values
* The set of data could be emitted in any order [2, 1, 4, 3]

## 3 Should duplicate values from multiple sets be ignored in interesting mode?

>  {
>     ""anyOf"": [
>       { ""field"": ""foo"", ""is"": ""inSet"", ""values"": [1, 2, 3, 4] },
>       { ""field"": ""foo"", ""is"": ""inSet"", ""values"": [1, 6, 7, 8] }
>     ]
>   }

But this test fails with the below. Note the duplicate null and 1.
Expected: [null], [1], [2], [6], [7]
but: [1], [2], [null], [1], [6], [null]
missing: [7]"

## 4 How are contradictions of constraints handled by the generator? **ANSWERED**

In scenarios where conflicting constraints are used across a field, how are these managed?

> Scenario: Running a 'inSet' request alongside a contradicting equalTo constraint should fail with an error message
>      Given there is a field foo
>        And foo is in set:
>        | "Test 1" |
>        | "Test 2" |
>        | "Test 3" |
>        And foo is equal to "Test 4"
>      Then I am presented with an error message
>        And no data is created

This example is a hard contradiction that cannot create anything (items equal to are not in set and vice versa).
- Do we generate an error message?
- It's not a syntax error so it's not a profile is invalid.
- Do we say that it just produces nothing?

**Answer:**
For these scenarios we get a null line (if null is allowed) as in both sets the commonality is null:

> `inSet` a b c (or line of nothing)
> `equalTo` X (or line of nothing)

- I cannot create in set values because conflict
- I cannot create equal to value because conflict
- I can create nothing because that's a common thread

If the field disallows null through `is not null` then no line is created.

## 5 How is null, null-ability and the reverse handled.

See issue thread: [https://github.com/ScottLogic/datahelix/issues/323](https://github.com/ScottLogic/datahelix/issues/323)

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

## 7 Interesting Mode Design Questions

**General**
* ~In interesting mode are multiple constraints managed by ANDing together or ORing together (like in violations)?~ **Decision: These constraints will be ORed together.**

**Equal to / InSet**
* Should we also emit a series of canned responses for the inferred type of the equalTo?

**Of Type**
* Should the canned responses that are emitted be extended to provide more interesting data? Currently the only ‘interesting’ string is “Lorem Ipsum” which is a very basic string.
* Should the canned responses of other types be emitted?

**Regex**
* Regex only uses the earliest character in the regex. Should we extend this to include other characters from the regex (the last character)?
* A containing regex could be any string of any length, how is an interesting string picked and created?
* How should multiple boundaries in a regex [abcXYZ] be handled? Should it create the boundaries around the gaps in the regex?
* Should any canned responses have a regex constraint applied so as to not be created in error?

**Of Length**
* This would create a length of whitespaces, what makes a length of whitespaces interesting data?
* Is there a risk that some systems will treat a length of whitespaces as a null or empty string?
* Should the canned string “lorem ipsum” be created when this is not the length specified?
* Should canned responses that are not strings be generated?

**longerThan**
* What is the longest string that can be produces, would it be interesting to emit that?

**a Valid (ISIN)**
* ISIN is not one of the canned string responses, so would ISIN be generated?
* Should valid ISIN be added to the canned responses for ofType string?
* Should the canned string “lorem ipsum” be created, as this is not an ISIN?
* Only three interesting ISINs are created, do these cover enough interesting ISIN cases? How have these been picked?

**Greater Than**
* Should this create values +1 and +2 of the value requested?
* How should decimal values behave?
* What happens when we request a value greater than the 32 bit value of 2147483646? There’s no upper boundary canned response, so what gets generated?
* Should we create the celing boundary for big decimal as an interesting number?
* Are integer / float / big decimal thresholds interesting numbers to generate from a business value, why not create any decimal values etc… instead?

**Less Than**
* What happens when we request to create data lower than the 32bit threshold of -2147483648? There’s no lower boundary canned response, so what gets generated?
* Should we create the floor boundary for big decimal as an interesting number?
* Are integer / float / big decimal thresholds interesting numbers to generate from a business value, why not create any decimal values etc… instead?

**granularTo**
* There is no understanding of what granular To will do, this needs to be designed.
* GreaterThan + GranularTo: would this create the "greater than value" +"granular value"?

**After**
* Currently the system creates the value + one second (smallest possible after value) – Is this interesting from a business perspective? What should be the unit of before/after used in interesting mode to generate values?
* Are there specifically interesting dates that we should add (leap years, millenniums, epoch dates)?

**Before**
* Currently the system creates the value - one second (smallest possible after value) – Is this interesting from a business perspective? What should be the unit of before/after used in interesting mode to generate values?
* Should we only generate the canned response of 0000-01-01T00:00:00.000 for all interesting before values?
* Are there specifically interesting dates that we should add (leap years, millenniums, epoch dates)?