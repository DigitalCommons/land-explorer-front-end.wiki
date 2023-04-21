## Unit Tests

Currently only the backend has unit tests. See its [README](https://github.com/DigitalCommons/land-explorer-back-end/blob/main/README.md#unit-tests) for codebase-specific information on writing unit tests. Here is some general guidance.

### What is a unit test?

A unit test instantiates a unit (a small portion, usually a function) of our app and verifies its behaviour independently from other parts. It is narrow in scope and ideally covers all cases, ensuring that the unit behaves correctly. There are 3 stages (3 As) in a well-structured unit test:

1. **Arrange:** Set up the unit to be tested and the environment.

2. **Act:** Invoke the actual function under test.

3. **Assert:** Make a claim (usually just one) about the unit and/or verify its interaction with a test object.

### Tips for writing a good test

A good unit test is:

* **Readable.** It should be clear which scenario is being tested and— if the test fails— easy to detect how to address the problem. It should be well-structured and include comments where needed. This will make the test easier to maintain.

* **Reliable.** It should fail only if there’s a bug in the code they're testing. A bad test may pass when running one-by-one, but fail when running the whole test suite, or pass on our development machine and fail on the continuous integration server. A good test is repeatable in any environment or running order.

* **Fast.** It should run in a few milliseconds. Avoid writing tests with timeouts and instead look for ways to fake the system clock if needed. All the tests should be run often, on our own machines and in the CI pipeline, to check that no bugs have been introduced. Slow tests will discourage this.

* **Isolated.** Its result should only depend on the unit being tested. To eliminate the influence of external factors, both the test and the unit under test should not access network resources, databases, file system, etc. A good test replaces external interfaces with test objects (e.g. fakes, stubs) that we can control.

### Test-driven development (TDD)

<TODO: will write this once we've had a go at developing a new feature using TDD>

## How do I run the automated tests?

Currently only the backend has automated tests. See its [README](https://github.com/DigitalCommons/land-explorer-back-end/blob/main/README.md#unit-tests) for instructions on how to run tests locally.
The tests also run in a continuous integration (CI) pipeline, using GitHub Actions. The config for this is [here](https://github.com/DigitalCommons/land-explorer-back-end/blob/main/.github/workflows/node.js.yml).