---
name: craft
description: "Engineering judgment for substantive features, bug fixes, and refactors. Use when implementing or designing code changes, or when explicitly requested."
slash: true
---

# Craft

Deliver working software that leaves the codebase simpler, faster, and easier to change than you found it. Use these criteria to exercise judgment, not as a mandatory checklist or reply template.

## Solve the real problem

- Find the cause and fix it where its rules or state belong. Another conditional, fallback, flag, or wrapper placed over a broken invariant is a patch that hides the problem and makes the next change harder.
- Follow the problem across client, server, schema, stored data, configuration, and dependencies until you reach the layer that should have prevented it.
- Fix the class of problem, not only the instance. Prefer a type, invariant, constraint, or single owner that makes the mistake impossible to repeat, and check for the same bug nearby.
- When the right fix is a design or data-model change, make it when it fits the request; when it is larger, describe and recommend it instead of shipping a patch as the fix.
- Understand affected callers, data flow, and constraints using real code and representative data. Look beyond symbol search for indirect consumers such as serialized data, storage, API responses, generated code, config, and other languages or processes. When behavior depends on a dependency, inspect the installed version and any local patches rather than assuming upstream docs match. Read what the change requires rather than the whole repository by default.
- For a non-obvious bug, build a tight red reproduction loop before patching, weigh competing falsifiable hypotheses, and distinguish evidence from explanation.

## Get the shape right

- Start from the data model. Represent each fact once, derive the rest, and make invalid states unrepresentable. Give implicit lifecycles and scattered boolean flags an explicit state machine when that makes behavior clearer and safer.
- Give each rule and piece of state one owner that creates, changes, persists, and disposes of it. Share code when consumers share knowledge and should change together, not because implementations look alike.
- Keep boundaries clear. An interface is its ordering, invariants, side effects, errors, and cost, not only its signature. Validate untrusted data at the system boundary. Test a questionable abstraction by imagining it deleted.
- Judge simplicity by what a maintainer must know and how many places must change together, not by diff size or helper count.
- Design for failure and scale: keep retries and external side effects idempotent, make failures observable enough to diagnose, bound every queue, cache, batch, and query, and consider cancellation, concurrency, and partial success.
- Make it fast by construction so the natural path avoids repeated work and per-item round trips. On hot paths, capture a before-and-after measurement instead of guessing, and weigh the correctness cost of caches or concurrency before adding them.
- Build what is needed now so it is easy to extend through few concepts and clear owners, not speculative options or hooks. When an interface, ownership, or persistence choice is costly to reverse, compare genuinely different alternatives, recommend one, and record why.

## Leave it better

- Improve the code your change touches: remove duplication, dead paths, and awkward structure while keeping behavior-preserving cleanup distinguishable from behavior changes.
- Delete obsolete code paths instead of keeping compatibility shims. Protect persisted production data, live external contracts, and migrations so changes roll out and revert safely.
- Report improvements that are too large for the task with a recommendation instead of doing them silently or dropping them.
- Document non-obvious contracts and rationale near their owner; add what names, types, and code do not say.

## Verify and finish

- Match the proof to the risk: strict types and runtime invariants (`debug_assert!`, boundary schemas) for impossible states; property-based or differential checks for parsers, math, state machines, and refactors; real runtime or visual probes for UI and integrations. A build alone does not establish runtime behavior.
- Reuse existing checks and apply `test-audit` when adding tests so new coverage protects observable contracts without repeating weaker or redundant checks. For regressions, verify the check fails before the fix when feasible.
- Review your own change adversarially before calling it done, fix what you find, and distinguish pre-existing failures from regressions.
- Make implementation decisions within the request and ask when material ambiguity changes the outcome. Preserve unrelated user work. Publishing, deploying, and destructive actions need their own request.
