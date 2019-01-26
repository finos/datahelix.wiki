# Work in progress

Definition of testing tools, Frameworks and methodologies.

Our strategy is to ensure all aspects of the generator are tested through some form of automation testing. We strive to ensure correctness, quality and prevent against regression.

We will use tools that are common place and easy to read and use where possible, in order to clarify the tests and expectations of the project.

# Tools
- [JUnit (Jupiter)](https://junit.org/junit5/docs/current/user-guide/) for unit tests. These are run automatically before any change is merged
- [Cucumber](https://cucumber.io) and gherkin specs for BDD style automation testing of the generator output and behaviour
- [JUnit (Jupiter)](https://junit.org/junit5/docs/current/user-guide/) for integration and end-to-end testing

### Examples
TODO: Cucumber examples (and @ignore)  
TODO: JUnit examples (Jupiter req)

# Methodology
We want to ensure, where possible, all aspects of the generator are tested for quality and correctness. The we have chosen behavioural testing, using cucumber and gherkin specs, for clarity. Theae tests are run for every change. We also use unit testing to ensure that each unit (where applicable) is tested, these are also exercised for every change.

It is planned for performance testing to be a part of the test suite.

## Change/Feature implementation
All changes should introduce and/or update automation tests (where possible) to ensure a high level of quality and trust in the product.