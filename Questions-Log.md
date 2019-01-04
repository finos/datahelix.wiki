# Open Questions

## 1 "For multiple fields (or if statements) where fields are set to "is not null" what happens when field data is a contradiction?

> Foo is in set [1,2,3,4]
> Foo is equal to ""X""
> Foo can not be null
> Bar is in set [""a"", ""b"", ""c""]

> If Bar equals 1 then ""a"" else ""b""

individually the fields work but when tied together we cannot create anything for foo (not allowed empty lines) so no lines are produced.
- Do we error?
- Do we just create nothing and loose Bar values?"

## 2 "How do we select interesting values from a set?

as a test tool we want interesting values to be generated that exercise the system in interesting (but valid) ways:
- Boundaries of value
- Boundaries of lengths
- Special or unusual Characters
- Formatting variations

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

# Resolved Questions

## 4 How are soft contradictions handled by the generator?

> Scenario: Running a 'inSet' request alongside a contradicting equalTo constraint should fail with an error message
>      Given there is a field foo
>        And foo is in set:
>        | "Test 1" |
>        | "Test 2" |
>        | "Test 3" |
>        And foo is equal to "Test 4"
>      Then I am presented with an error message
>        And no data is created

Hard contradiction that cannot create anything
- Generate an error message?
- It's not a syntax error so it's not a profile is invalid.
- Or do we want to say that it just produces nothing?

**Answer:**
we get a null line:

`inSet` a b c (or line of nothing)
`equalTo` X (or line of nothing)

- I cannot create in set values because conflict
- I cannot create equal to value because conflict
- I can create nothing because that's a common thread

Unless we say `is not null` then it creates no line
