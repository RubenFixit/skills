---
name: cosmos-v4
description: Conventions and pitfalls for writing Ball Aerospace COSMOS v4 (4.x, such as 4.5) Ruby scripts, Script Runner procedures, Test Runner suites, and command and telemetry definitions. Use when writing, reviewing, or debugging COSMOS v4 procedures, test groups, utilities, or cmd_tlm files. Not for OpenC3 or COSMOS 5 and later, which have a different API.
---

# COSMOS v4

## Goal

Write COSMOS v4 scripts that read like the procedures already in the project, run cleanly under Script Runner and Test Runner, and fail in ways an operator can act on. COSMOS v4 is the Ruby, Qt desktop version. OpenC3 and COSMOS 5 and later look similar but differ in API, configuration, and tooling, so check which version a project uses before you rely on examples.

References: the [scripting guide](https://ballaerospace.github.io/cosmos-website/docs/v4/scripting) and [scripting best practices](https://ballaerospace.github.io/cosmos-website/docs/v4/scripting-best-practices). Read them before designing new utilities. Read the project's existing procedures and helpers too, and follow their patterns over generic Ruby style.

## How Script Runner runs code

Script Runner and Test Runner instrument each line so they can highlight it, pause on it, and retry it. This affects how you write code:

- `load_utility` (also available as `require_utility`) instruments the loaded file, so the runner shows each step inside its methods. Plain `require` doesn't instrument the file, so its methods run as a single step. Choose based on whether operators need to watch the steps.
- The instrumentation rewrites code line by line, and some Ruby constructs break under it. Squiggly heredocs (`<<~`) in an instrumented file have caused syntax errors, and the best practices advise against single-line conditionals (`do_x if y`). Use plain multi-line forms, and check that an instrumented file still loads after you edit it.
- The scripting API (`cmd`, `tlm`, `wait_check`, `check_expression`, `message_box`, `ask`, and so on) is already available in procedures and test groups. Call it directly. Don't reach for it with `Object.send` or by building lambdas inside expression strings. Why: both make the script hard to read and hide the step from the runner's log.

## Checks and waits

- Methods ending in `_check` (`check`, `wait_check`, `check_expression`, `wait_check_expression`, `check_tolerance`, and others) already verify the value, log the result, and raise on failure. Don't follow one with a manual read and comparison of the same value.
- To wait for fresh telemetry rather than a cached value, read the packet's `RECEIVED_COUNT` and then `wait_check` that it has increased.
- Give each wait a timeout sized to the operation. When a timeout has to grow a lot (for example, an erase that takes minutes), say why in a comment.

## Logging and output

Every command, check, and telemetry read already writes a line to the log. Gather diagnostic values and print them once at the end, or write them to a file, instead of calling `puts` after each step. Why: step-by-step prints bury the result in an already busy log.

## Errors and stopping

With Pause on Error enabled, an exception pauses the script so the operator can retry or stop. Operators often turn it off for unattended runs. With Pause on Error off and "Continue Test Case after Error" on, a failing line is logged and the script goes on to the next line, so a plain `raise` doesn't end the run. For failures that must end the run (a missing prerequisite, or an operator declining a required step), raise `Cosmos::StopScript`, ideally from a small project helper that also logs the reason. Test Runner records the case as STOP and stops the run. To skip a case that can't apply, raise `Cosmos::SkipTestCase` with a message, and it's recorded as SKIP. Use `message_box` or `ask` when the operator has a real choice, and stop the script when the answer means it can't continue.

## Test Runner

- A test suite (`Cosmos::TestSuite`) groups test groups (`Cosmos::Test` subclasses). Test cases are methods whose names start with `test_`. Groups and suites can define `setup` and `teardown`.
- Test Runner finds every method whose name starts with `test` and runs them sorted by name, not in the order they're defined. Zero-pad the numbers (`test_01_...`, `test_02_...`) so that order is the order you intend, which matters for setup steps that later cases depend on.
- Test Runner can run a single case without running the group's `setup` first. Cases that depend on group setup should detect this and run setup themselves.
- Suites are registered in the Test Runner configuration under `config/tools/test_runner/`. A new suite or group isn't visible until it's registered there.
- The project's `script_utils`-style helpers (where they exist) and its results writer usually encode team conventions. Reuse them instead of writing parallel helpers.

## Command and telemetry definitions

The `cmd_tlm` files are COSMOS's view of the interface, not necessarily the interface's real limits. When a target's backend accepts more than the definition exposes (more repeated fields, longer strings), you can usually extend the definition with more `APPEND_PARAMETER` or `APPEND_ITEM` lines instead of changing the backend. Check the backend first. Files that start with a "Generated by" header come from a generator script: change the generator or its inputs, not the output.
