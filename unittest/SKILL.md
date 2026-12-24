---
name: unittest
description: >-
  Design, write, review, or debug unit tests in any programming language.
  Use for behavior-focused test cases, regressions, fixtures, test doubles,
  deterministic execution, and diagnosing flaky unit tests.
---

# Unit Testing

A unit test exercises a small behavior through an interface its callers use.
The unit can be a function, object, or cohesive module. Set its boundary around
the behavior and the dependencies you need to control.

## Work with the project

- Find the test runner, focused invocation, and conventions in nearby tests,
  project instructions, or CI configuration. Reuse the runner, assertion helpers,
  fixtures, and naming conventions that fit the case.
- Identify the contract from specifications and callers. Test inputs, results,
  state changes, or side effects that callers can observe. Use an integration
  test when correctness depends on the real interaction with a dependency.
- For a bug fix, capture the smallest reproducing input. Run the new test against
  the old behavior when possible and confirm it fails at the relevant assertion.
  For a refactor, establish passing coverage of the behavior to preserve first.

## Choose cases from the contract

- Cover a representative success, the boundaries where behavior changes, and
  reachable failure paths. Add cases for distinct rules, states, or past bugs.
  For an inclusive limit, check equality and the nearest values on either side
  when they are valid inputs to the interface.
- For a rejected operation, assert both the reported failure and any guarantee
  about state or side effects. Include repeated calls, retries, or transitions
  when the contract specifies what happens next.
- Use a parameterized test for cases with the same setup and assertion shape.
  Give each case a name or input label the runner can report. Write separate
  tests when scenarios need different setup or verify different behavior.

For example, reserving a positive number of items succeeds if enough are
available. A failed reservation leaves inventory unchanged. With three items
initially available, run each case with fresh inventory.

| Requested | Expected result | Remaining |
| --- | --- | --- |
| 0 | Invalid quantity | 3 |
| 1 | Success | 2 |
| 2 | Success | 1 |
| 3 | Success | 0 |
| 4 | Insufficient inventory | 3 |

## Write tests that explain failures

- Name each test for the condition and expected behavior. Keep the setup,
  action, and assertions easy to find. Put inputs and expected values that
  explain the behavior in the test. Share incidental setup through small helpers.
- Use explicit expected values or an independent source of truth. Assert the
  meaningful fields and guarantees. Check exact order, formatting, call counts,
  or message text when those details are part of the contract.
- Treat coverage reports as a way to find untested paths. For each new or
  revised case, identify a plausible regression its assertions would catch.

## Isolate dependencies and control nondeterminism

- Use small, deterministic real collaborators when practical. Use a stub or
  fake when you need to control a response, state, or failure. Verify calls to a
  collaborator when the interaction itself matters, such as publishing once
  after a successful operation.
- Give each test fresh mutable state. Use isolated temporary resources when
  needed and restore global settings even when a test fails. Check that the test
  can run alone and in a different order within the suite.
- Control time, randomness, and asynchronous scheduling at their boundaries.
  Use a controllable clock, record a randomized test's seed for replay, and
  wait for an explicit completion signal with a bounded timeout. Use the same
  inputs on reruns when investigating an intermittent failure.

## Run and diagnose

- Run the focused case and confirm the runner discovered it. Then run the
  enclosing suite to catch interference and regressions in affected callers.
  Report which checks ran and any failures or execution blockers.
- For a flaky test, compare isolated and suite runs. Look for shared state,
  uncontrolled time, order dependence, or unfinished asynchronous work. Fix the
  cause while preserving the original assertion of behavior.
