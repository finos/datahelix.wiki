# Work in progress

Definition of testing tools, Frameworks and methodologies.

Our strategy is to ensure all of the generator to be tested through some form of automation testing, to ensure correctness, quality and prevent regression.

# Tools
- [JUnit (Jupiter)](https://junit.org/junit5/docs/current/user-guide/) for unit tests. These are run automatically before any change is merged
- [Cucumber](https://cucumber.io) and gherkin specs for BDD style automation testing of the generator output and behaviour
- [JUnit (Jupiter)](https://junit.org/junit5/docs/current/user-guide/) for integration and end-to-end testing

# Methodology
** Methods **

It is planned for performance testing to be a part of the test suite.

All changes should introduce and/or update automation tests (where possible) to ensure a high level of quality and trust in the product.

TODO: Cucumber examples (and @ignore)  
TODO: JUnit examples (Jupiter req)