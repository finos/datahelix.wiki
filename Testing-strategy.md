Our strategy is to ensure all aspects of the generator are tested through some form of automation testing. We strive to ensure correctness, quality and prevent against regression.

We will use tools that are common place and easy to read and use where possible, in order to clarify the tests and expectations of the project.

# Scope
In addition to unit testing and integration testing for all components ad developed the following will be considered in scope for cucumber based, automated, behavioural tests:
- Validation of the combination of constraints to generate data.
- Validation of the combination strategies (Full / Pinning) to generate data.
- Validation of the violation of profiles for combination of constraints.
- Validation of interesting data generation mode (validating / violating) to generate data.

# Tools
- [JUnit (Jupiter)](https://junit.org/junit5/docs/current/user-guide/) for unit and integration tests.
- [Cucumber](https://cucumber.io) and gherkin specs for BDD style automation testing of the generator output and behaviour. See [Using the Cucumber framework](https://github.com/ScottLogic/datahelix/blob/master/docs/CucumberSyntax.md) for more detail.

All of the above are run automatically before any change is merged.

### Examples
#### Cucumber (gherkin specs)

```gherkin
Background:
     Given the generation strategy is full

Scenario: Running an 'inSet' request that includes strings with roman alphabet lowercase chars (a-z) only should be successful
     Given there is a field foo
       And foo is in set:
       | "aaa" |
       | "aab" |
     Then the following data should be generated:
       |  foo  |
       | null  |
       | "aaa" |
       | "aab" |
```

All cucumber scenarios are run automatically for every pull request. To prevent a scenario from running automatically, you can add the `@ignore` tag. You should include a reason for why it has been ignored. Ideally an issue ticket should be referenced (and created if necessary) for the task of including (removing the `@ignore` tag).

```gherkin
@ignore #description of why test is ignored, to be investigated/resolved in #123
Scenario: ...
```

#### JUnit (Jupiter) 
```java
public class FixedFieldTests {
    @Test
    public void getFieldSpecForCurrentValue_fieldSpecNullAndCurrentValueNull_returnsFieldSpecWithSetRestrictionsAndNotNullRestrictions() {
        FixedField fixedField = new FixedField(
            new Field("Test"),
            Stream.of(new ArrayList<Object>() {{ add(null); }}),
            FieldSpec.Empty,
            mock(ReductiveDataGeneratorMonitor.class)
        );

        // Stream must be collected to set the current value
        fixedField.getStream().collect(Collectors.toList());
        FieldSpec fieldSpec = fixedField.getFieldSpecForCurrentValue(); 

        Assert.assertNotNull(fieldSpec.getSetRestrictions()); 
        Assert.assertNotNull(fieldSpec.getNullRestrictions()); 
        Assert.assertEquals(Nullness.MUST_NOT_BE_NULL, fieldSpec.getNullRestrictions().nullness);
    }
}
```

Things to remember:
* Use the JUnit Jupiter `org.junit.jupiter.api.Test` annotation
* Use the [_AAA_](https://medium.com/@pjbgf/title-testing-code-ocd-and-the-aaa-pattern-df453975ab80) pattern for test layout, readability is key
* Include `//Arrange`, `//Act`, `//Assert` if you think it helps, otherwise it is acceptable to use whitespace to define the groups
* If you `@Disable` tests, include a reason and a issue reference for resolution
* Ensure test fixtures are in the same (test) package as production code
* Ensure fixture class is named `<production-class-name>Tests`, like in example above
* Name each test appropriately, should be in the format `<method>_<scenario>_<expectation>`
* Ensure each test is focused to one aspect, don't test more than one thing at a time
* Use `@BeforeAll` or `@BeforeEach` annotations over methods that can reduce repetition for all/every test

### Examples

#### Good
```java
@Test
void equals_fieldSpecHasSetRestrictionsAndOtherObjectSetRestrictionsNull_returnsFalse() {
    FieldSpec fieldSpec = FieldSpec.Empty
        .withSetRestrictions(new SetRestrictions(null, null), null);

    boolean result = fieldSpec.equals(FieldSpec.Empty);

    Assert.assertFalse(
        "Expected that when the field spec has set restrictions and the other object set restrictions are null a false value should be returned but was true",
        result
    );
}
```

Why:
- Test is clearly named
- Groups are clearly deliniated, by whitespace, for the AAA structure
- There is only one thing being tested at a time
- The test method is short and can be seen on one screen at any time

#### Bad
```java
@TestFactory
Collection<DynamicTest> decisionTreeOptimiser_givenProfileInputs_resultEqualsProfileOutputs() {
    return doTest(new OptimiseTestStrategy());
}
```

Why:
- What is being tested, `doTest()` could do any number of things
- There is no arrange, act or assert groups
- There is no clarity over what is being asserted or clarity over what is being tested

# Methodology
We want to ensure, where possible, all aspects of the generator are tested for quality and correctness. The we have chosen behavioural testing, using cucumber and gherkin specs, for clarity. This allows for clear and efficient testing of the generator with the real-world in mind.

We also use unit testing to ensure that each unit (where applicable) is tested.

It is planned for performance testing to be a part of the test suite.

### Change/Feature implementation
All changes should introduce and/or update automation tests (where possible) to ensure a high level of quality and trust in the product.