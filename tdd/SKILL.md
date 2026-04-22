---
name: tdd
description: Enforce Test-Driven Development (TDD) using the Red-Green-Refactor cycle. Use this skill whenever the user asks to implement a feature, add a method or class, fix a bug, or write any new production code — even if they don't say "TDD" explicitly. Trigger before writing any implementation. Supports Ruby (RSpec, Minitest) as primary, and JavaScript/TypeScript (Jest, Vitest, Mocha) as secondary.
---

# TDD Skill

## Detect the Language and Framework

Check the project root before doing anything else. For Ruby, look for a Gemfile, .rspec file, or spec/ and test/ directories. For JavaScript or TypeScript, look for package.json and any jest.config, vitest.config, or .mocharc file.

Once the language is identified, load the relevant reference file before writing any tests or code:
- Ruby: read references/ruby.md
- JavaScript or TypeScript: read references/javascript.md

If the framework is ambiguous, inspect the Gemfile or package.json directly to resolve it.

Run commands:
- RSpec: `bundle exec rspec`
- Minitest: `bundle exec rake test`
- Jest: `npx jest`
- Vitest: `npx vitest run`
- Mocha: `npx mocha`

## The Red-Green-Refactor Cycle

Follow these three phases in strict order on every iteration.

### Phase 1: RED

Write a test for one specific behavior before writing any implementation. Run the test suite and confirm the new test fails. Verify it fails for the right reason — a missing method, wrong return value, or unmet expectation — not a syntax error or import failure. If the test passes immediately, the behavior already exists or the test is incorrectly written. Do not proceed until the test fails meaningfully.

### Phase 2: GREEN

Write the minimum implementation required to make the failing test pass. No additional logic, no abstractions beyond what the test demands, no opportunistic refactoring. Run the full test suite and confirm all tests pass. If previously passing tests now fail, fix them before moving on.

### Phase 3: REFACTOR

With all tests passing, improve the code's structure without changing its behavior. Remove duplication, improve naming, and extract concerns only where it genuinely reduces complexity. Run the test suite again and confirm everything still passes. Commit after this phase.

## Pre-implementation Gate

Before writing any production code, confirm all of the following:

- A test file exists in the correct location for the framework
- The test names one specific behavior
- The test runs without errors (it may fail, but it must be runnable)
- The test fails with a meaningful, expected error message
- You understand why it fails

Do not write implementation code until all five conditions are met.

## One Behavior Per Test

Each test must specify exactly one behavior. If a test name contains "and", it should be split into separate tests. Prefer one assertion per test. Multiple assertions are acceptable only when they are logically inseparable — for example, verifying both parts of a returned pair.

## Naming Conventions

Ruby with RSpec: test files go in spec/ with a _spec.rb suffix. Describe blocks use the class name. Individual tests use `it 'description'`. Setup uses `before` blocks and `let`.

Ruby with Minitest: test files go in test/ with a _test.rb suffix. Test classes inherit from Minitest::Test. Individual tests are methods prefixed with `test_`. Setup uses a `setup` method.

JavaScript and TypeScript: test files are co-located with source using a .test.js, .test.ts, .spec.js, or .spec.ts suffix, or collected in a __tests__ directory. Describe blocks and it blocks follow the same pattern across Jest, Vitest, and Mocha. Setup uses beforeEach.

## Mocking Policy

Use real objects for your own domain logic. Mock only at system boundaries: HTTP clients, email delivery, payment gateways, and time-dependent functions like Date.now(). Excessive mocking produces tests that pass even when the real system is broken.

## Common Mistakes

Writing implementation before a test is the most common failure. Others include testing internal method calls instead of observable behavior, writing tests that cover multiple behaviors at once, skipping the RED phase because the test "looks right", refactoring during the GREEN phase before all tests pass, and mocking internal collaborators that should be exercised with real logic.
