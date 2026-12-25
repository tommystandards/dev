---
name: testing
description: "Use when writing, changing or reviewing tests in any language: what to test, what a test asserts, or whether it uses a mock, fake or stub."
---

# Testing

Owns which tests to write: each test's behaviour, tier, assertions, doubles, waits and operating systems. A language's testing convention, such as `python:testing`, owns layout, names, fixtures and how doubles are built; [verification](../verification/SKILL.md), where checks run and failing tests; [delivery](../delivery/SKILL.md), a defect's regression test.

- Test each behaviour once across every tier, through the interface its callers use, reaching a private helper through its public callers. Before adding a test, look in every tier for one that covers the behaviour or runs its scenario, and extend that instead. Name a test after its behaviour, or its scenario when it checks several.
- Unit-test logic with many cases of its own, such as a calculation, validator, decision table or state transition, in memory with no database, network, host or container. Integration-test code that connects things, such as a handler, service, repository, adapter or wiring, through its real entry point against real infrastructure reset between tests. When unsure, write the integration test. Where a unit test holds a rule's cases, run only one of them through the real entry point, to prove the wiring. Run the focused tests locally; CI runs the integration tier on the PR head.
- Tier a regression test by the code that failed, and show it failing before the repair as delivery says.
- Assert on the result or state a caller can observe, so the test fails when the behaviour breaks; rewrite or delete one that passes with the code under test stubbed out. Assert on a call only when the call is the behaviour: its count or order matters, or no real implementation or fake can show the effect.
- Use a collaborator's real implementation. Double only a boundary the test can't own, such as the network, clock, randomness, another service or a paid API, and prefer a fake there, including a fake of a port the project defines for it. Move a test that needs several mocked collaborators to the nearest real boundary.
- Write the fewest tests that cover each behaviour and each failure a caller can observe, using one table-driven test for several inputs to one behaviour. Run a scenario with a costly setup, such as starting the whole program, once, in one test that checks everything it shows. Cut a test that exists only for a guard clause, delegation, accessor or coverage number, repeats another at any tier or pins an implementation detail. Keep every regression test, even one for a missing guard, and every behaviour a design's acceptance case covers, though you may fold them into a table or reword them to assert observable state, keeping each input and expected result.
- Wait for an asynchronous result, such as a process starting or ending, on its completion event or by polling for the asserted state, under a limit only a hang would reach on a loaded machine.
- Make each test pass on every operating system the project supports or its contributors develop on, marking one whose behaviour exists only on some to run only there.

## Check

For each test, name its behaviour and picture the code under test stubbed out; rewrite or cut each that would still pass, repeats another at any tier beyond the one case that proves the wiring, reruns another's costly scenario, reaches past the public interface, or mocks what it could own or fake. Check that each wait ends on the state it needs, and each test passes on every operating system above or is marked for its own.
