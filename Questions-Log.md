## 1 "For multiple fields (or if statements) where fields are set to "is not null" what happens when field data constraints result in a contradiction?

In scenarios where conflicting constraints used across a field resulting in no line being generated, how are these managed for tables or if statements where the other fields generate data?

> Foo is in set [1,2,3,4]
> Foo is equal to ""X""
> Foo can not be null
> Bar is in set [""a"", ""b"", ""c""]
> If Bar equals 1 then ""a"" else ""b""

individually the fields work but when tied together we cannot create anything for foo (not allowed empty lines) so no lines are produced.
- Do we error?
- Do we just create nothing and loose the Bar values?"

## 2 "How do we select interesting values from a set?

Currently in interesting generation mode we select the first two items from memory as the interesting values of a set, however is this what we want?

> As a test tool we want interesting values to be generated that exercise the system in interesting (but valid) ways:
> - Boundaries of value
> - Boundaries of lengths
> - Special or unusual Characters
> - Formatting variations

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

See issue thread: [https://github.com/ScottLogic/data-engineering-generator/issues/323](https://github.com/ScottLogic/data-engineering-generator/issues/323)