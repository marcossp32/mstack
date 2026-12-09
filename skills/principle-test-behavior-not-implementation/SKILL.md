---
name: principle-test-behavior-not-implementation
description: Writes and judges tests by what the code's users can observe (return values, errors, saved state, requests sent), so a test fails when behavior breaks and keeps passing when only the internals change. Puts tests where the code decides or calculates, runs for real what the system owns (its own database or files) and mocks only what lies outside it. Avoids mocking the code's own parts, asserting internal call order or that data was fetched, recomputing the expected value with the code under test, changing production code only so a test can reach it, and editing an assertion to match new internals. Use when writing, changing, reviewing or deleting tests, adding a regression test for a bug, deciding what to mock or assert, or when a test breaks after a change.
---

# Test behavior, not implementation

A test is a claim about what the code does for whoever uses it: a caller, an end user, another service. Test that, through the interface they use.

- **Behavior** is what users can observe: return values, raised errors, state they can read back, effects outside the code (a file written, a request sent, a message emitted).
- **Implementation** is what they cannot: private helpers, internal call order, intermediate data, which collaborator did the work.

## Why

A test pinned to internals breaks on every refactor and still misses real bugs, so people learn to ignore or rewrite it. A test pinned to behavior is the thing that lets you refactor safely.

## Two questions for each test

1. **If I break the behavior, does it fail?** Make the code return a wrong value, skip an effect or do it twice. If the test still passes, it proves nothing. Usual causes: an assertion looser than the contract, an expected value computed by the code under test, mocking the very thing being tested, or asserting on data the test built itself.
2. **If I change only the internals, does it still pass?** Rename a private helper, merge two functions, change the order of internal steps while keeping every result. If the test fails, it is pinned to the implementation.

A good test answers yes to both.

## What good looks like

- Tests sit where the code decides or calculates. Code that only passes values along is covered by the tests of whatever uses it; a test of its own would just restate it.
- Expected values are written out by hand from the requirement, not produced by the code.
- What the system owns runs for real (its own database, its files, its internal modules), and the test checks the state it ends in. A mock of it only confirms the calls the test scripted. Doubles replace what lies outside the system or cannot be controlled: another service, a paid API, the clock, randomness. If the test environment cannot run something the system owns, use the most faithful stand-in available and say what that leaves unchecked.
- A call is asserted only when the call is the behavior: an effect that leaves the system (an email sent, a message published, a request to another service) or a count that is itself the requirement (a cache that must not fetch twice). A call that only fetches data is a means: assert what the code did with the data.
- Each test name says the behavior it protects, in the user's terms.
- A regression test for a bug fails on the code before the fix (see `principle-prove-it-works`).

## Traps

- **Testing what is easy to reach instead of what matters.** A private helper is easy to call; the public function is what users rely on.
- **Changing production code so a test can reach it.** A helper made public, a getter, a flag or a test-only branch is code that ships only for the tests, and the test that uses it is pinned to internals. Go through the public interface. Logic too complex to test from there may be a unit of its own that deserves a public interface: propose that instead of opening a back door. Letting a test supply something outside the system (the clock, another service) is different: the design needs that seam anyway.
- **Making a failing test green by editing it.** When a test fails after a change, ask first whether the behavior changed. Changed by accident: the test did its job, so fix the code. Changed on purpose: write the new expected value from the requirement. Not changed: the test was pinned to internals, so rewrite it against behavior, or delete it if it protects none.
- **Coverage as a goal.** Lines executed say nothing about whether a wrong result would be caught.
