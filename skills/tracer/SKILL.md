---
name: tracer
description: Close measured coverage gaps with real CLI journeys. Match source branches to actions, fixtures and assertions, run cases, measure unique passing gains and maintain reviewed mappings separately.
---

# Tracer

Start with a real behavior. Identify its production caller, public action or event,
triggering state and observable result. Reuse the nearest meaningful scenario.
Finish with verified execution or a specific blocker for each attempted behavior.

Use the trusted CLI selected for this project and its matching package docs.
`tracer --help` shows supported commands. `tracer update --status --json` identifies
a managed installation. Resolve docs from the package containing `bin/tracer.mjs`.
Keep private captures, logs, manifests and reports outside pinned source and Git.

## 1. Check what already ran

Use retained evidence before writing tests. Batch adjacent ranges in one read.

```sh
tracer measure where --capture-set "$SET" --source "$FILE:$RANGE" --source "$HELPER"
tracer measure union --capture-set "$SET"
```

Use the first command for a behavior and the second for a compatible whole scope.
For captures from different builds use `measure gaps --capture-set "$SET"
--reference-root "$REF"` with a verified analysis root from that set.
The reference fixes the instrumented denominator. Reuse across builds requires
identical current and captured file bytes and the same instrumented line set.
Keep provenance groups separate. Missing, stale and uninstrumented code is unknown.

If no usable capture exists, inspect actual CLI discovery, choose a broad real
journey, pin the build and run the project's instrumentation adapter first.
A manual map or completed proposal is never required to start testing.

## 2. Find the next case

Inspect the configured app command and its arguments before running it.
Use `tracer actions` for discovery. For Scriv, save this catalog outside the checkout.

```sh
tracer app -- test --list --condition-branches > "$ROUTES"
tracer worklist --routes "$ROUTES" --capture-set "$SET" --reference-root "$REF" --replay --brief
```

Choose the largest actionable gap. Add repeated `--source PATH[:START-END]` to
focus on a behavior and its helpers. With a known action, even without captures,
use `tracer worklist --routes "$ROUTES" --action "$ACTION" --brief`.

Read `nextStep.kind` and `nextStep.lead`. Inspect the real case and its assertions
before using its argv. Omit `--brief` for ranked alternatives, full blockers and
batches. A matched selector or estimated gain is a lead, never execution.

| Finding | Next move |
| --- | --- |
| Already observed in a passing interval | Reuse it. Check assertion quality separately. |
| Previously passed on an older build | Replay the exact eligible selector on the new build. |
| Existing case and action | Exercise the missing input, failure, timing or recovery state. Extend the assertion at the same time. |
| Failed or mixed outcomes | Read the bound diagnostic. Repair the defect or fixture while preserving the assertion. |
| Action exists without a case | Add a variant in the relevant journey with realistic setup and an observable result. |
| No matching action | Check actual discovery, permissions, builds and callers. Add a narrow CLI route to the production entry point if needed. |
| Blocked or unknown | Record the missing prerequisite and continue independent cases. |

Use an owned fixture at the real dependency boundary. Exercise startup by launching,
callbacks via the event source and errors via the operation that can fail.
Use full sessions for asynchronous effects. A dispatch window may end too early.
Preserve permissions, authentication, user data and production guards.

When a path looks unreachable, review callers, registrations, dynamic dispatch,
exports and supported platforms. Only remove verified obsolete code within scope.
Keep unknown paths visible. Never force a branch or exclude difficult code for a score.

## 3. Run and measure

Run through `tracer app -- test` with the app's documented options. For Scriv,
deduplicate compatible selectors and repeat `--case 'ID#GROUP'` or `--case ID`
in a single invocation. Use `replayCandidates.batches` for recapture and
`nativeBatches` for leads that may need a condition. Review each selector.
Supply pinned app, manifest, build record and external output options.
Run startup batches separately with `--coverage-startup`. Keep failed evidence.

For Scriv, reuse one signed automation app and its pinned source for every
compatible batch. Launch it in place. Keep a new external receipt directory
for each invocation. Before rebuilding for a journey-only change, use the
adapter's build-source and journey-source manifests to check compatibility.
Rebuild for changed native inputs. Avoid copying a checkout or an app per
case. Leave compiler intermediates and LLVM indexes off unless debugging.

Keep the archive and source on the same APFS volume when possible.
`coverage/analysis/analysis.json` reports `apfsClonedFiles` on newer adapters.
Clones are independent files that can share blocks. Report filesystem free
space separately from folder totals. For older runs preview
`tracer app -- test compact --archive "$ARCHIVE" --prune` and review its
candidates before applying. Keep signed builds that are still referenced,
source pins, import receipts, raw endpoints, exports and datasets.

After a completed Scriv capture with imported intervals, run the following.

```sh
tracer measure batch --baseline-capture-set "$SET" --receipt "$RECEIPT" \
  --reference-root "$REF" --output "$NEW_DIR"
```

Repeat `--receipt` for additional runs. Use a new external directory. When the
reference changes, add `--baseline-reference-root "$OLD_REF"` and report the
denominator change separately. Continue with the resulting `captures.json`.
For other adapters use their verified capture sets and `measure gaps` comparisons.

Report each batch's exact scope, source/build, cases, elapsed time, unique
passing lines gained and lost, remaining gaps and numerator/denominator.
If a case adds zero target lines, inspect setup, dispatch, timing and capture
boundaries before repeating it. Continue until the agreed scope is verified or
only concrete blockers remain. Never sum overlapping intervals. A line hit
establishes neither individual action causality nor a correct outcome.

## 4. Maintain the evidence

- Keep discovery, action/condition declarations and reviewed entry-point and
  branch pins with the runnable cases. Refresh discovery after changes.
- Read `docs/measured.md` before import. Retain cumulative before/after exports,
  run, probe, source, tool and executable identities, and digest-bound outcomes.
  Never reconstruct build hashes. Check imported datasets with `measure check`.
- For manual links inspect both ends, keep exact ordered actions including repeats,
  use narrow assertion-bearing steps and explain why they match. Review stale
  ranges before `unlink` and `link`. Preserve unrelated records and historical
  evidence. Use one integrator. Run `check` and `report --json` on the final tree.
- Keep proposed mappings, semantic audits, manual links, CLI support, actual
  test results and measured execution distinct. Preserve configured minimums,
  scope and restrictions. Mark only reviewed comment-only lines.
- For deeper investigation see `docs/route-bindings.md` for capabilities,
  compiler maps, caller and dispatch evidence, `docs/proposals.md` and
  `docs/audit-queue.md` for planning, and `docs/schema.md`, `docs/comments.md`
  and `docs/ignores.md` for manual accounting.
- Use `docs/updates.md` for installation. Preserve local customizations and
  opt-in update settings. Skill installation and project-instruction edits
  require separate authorization. Respect `TRACER_NO_UPDATE=1`.
