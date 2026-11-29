---
name: testing-guide
description: How to write tests worth keeping, what to mock, and what never to do to make a test pass. Read when writing or changing tests, or when a brief or another skill names it.
---

# testing-guide

Reference for any agent writing or changing tests. It has no steps of its own.

A test is worth keeping when it fails if the behaviour breaks and passes however the insides are rewritten. A test that cannot fail, or that fails on every refactor, costs more than it gives. No new test is better than a bad one.

## What to test

Test behaviour that someone using the code relies on, through the interface they use. The test's name says what the software can do: "a user can check out with a valid cart".

- Go through the public interface to set up, to act and to check the result. A test that reads the database directly to confirm a save is tied to the storage, when the real question is whether the saved thing can be fetched.
- Add the fewest tests that cover the behaviour. Extend an existing test where one covers the same ground.
- Put effort where a break would hurt: the main paths and the complicated logic. Not every edge needs a test.

## Where the expected value comes from

Take the expected value from the spec, a worked example or a known literal. If the test computes it the way the code does, the two can never disagree and the test passes by construction.

```
bad:   expect(total(items)).toBe(items.reduce((s, i) => s + i.price, 0))
good:  expect(total([{price: 10}, {price: 5}])).toBe(15)
```

## See it fail

See each new test fail for the right reason, at least once. Either write it before the code, or write it after and break the behaviour for a moment to watch it fail. A test never seen failing may be one that cannot.

Writing the test first is allowed and not required. For a bug fix it comes cheaply: the test that reproduces the bug is the one to write first.

Two changes tell you whether a test is sound. Break the behaviour, and the test must fail. Rewrite the insides without changing behaviour, and it must pass.

## What to mock

Mock only what you cannot run in a test: an outside service, the clock, randomness. Use the real thing for your own modules, and a test database where one is practical.

A test that checks a mock was called tests the wiring and not the behaviour. Check the result the caller sees.

## When a test stands in the way

Do not weaken, skip or delete a test to get the suite to pass. An agent that changes the test until the code passes has hidden the failure the test was there to show.

- If the test is right, the code is wrong; fix the code.
- If the test is wrong, because the behaviour was meant to change or the test was bad to begin with, change it and say so by name in your report, with the reason.

A run that executed no tests has not passed, whatever its exit code. Check that the tests you wrote ran.
