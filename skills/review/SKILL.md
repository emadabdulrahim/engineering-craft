---
name: review
description: "Adversarial code review for whether a change is the right solution, actually holds up, and leaves the area cleaner. Use when asked to review code, a diff, a branch, or a PR, and before calling substantial work done."
slash: true
---

# Review

Read the change and its surrounding code as the engineer who will own it in production. Work through these questions in order, because an earlier flaw often makes later details moot.

## 1. Is this the right solution?

Apply the bar in `craft`: does it fix the cause at the owning layer and leave the design simpler, or does it patch a symptom and increase what future maintainers must keep in sync? If a clearly better design exists starting fresh, say what it is and what it would cost.

## 2. Try to break it

Trace real inputs and failure paths beyond the immediate diff:
- Indirect consumers symbol search misses: serialized data, stored records, API payloads, generated code, config, and consumers in other languages or processes. When safety depends on a library, check the installed version and local patches rather than upstream docs.
- Empty, boundary, ordering, concurrency, teardown, and partial-failure cases.
- Production safety: idempotency on retries, crash windows across DB and external side effects, persisted-data or migration reversibility, and diagnosable errors.
- Performance and bounds: unbounded queries, queues, or caches, and missing before-and-after measurements on hot-path claims.
- Proof quality: verify that the tests or runtime checks actually exercise what changed on real paths (not mocks that hide the mechanism) and would fail if the behavior broke.

## 3. What did it leave behind?

Check the touched area for new duplication, code the change made dead, stale names or comments, and small nearby cleanups worth folding in while the area is open.

## What to do with findings

- Confirm every finding by reading the code path or running it first. Distinguish source inspection, inference, and executed checks, separate confirmed problems from suspicions, and keep unverified assumptions explicitly unresolved rather than calling the change safe.
- Rank findings by consequence and prefer a few that matter over a long list of minor notes. When the change is sound, say so and state what you checked.
- Before asking for a new test, apply `test-audit`: name the behavior it protects, the credible regression that would fail it, and why existing checks miss it.
- On your own work (or when asked to fix), apply small, safe fixes and re-verify; report larger or riskier improvements with a recommendation. On someone else's change, report and recommend only.
