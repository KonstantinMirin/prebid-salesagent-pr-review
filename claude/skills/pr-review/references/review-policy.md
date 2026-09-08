# Review Policy — the reviewing bar

The non-negotiable priorities every review agent and the synthesis step apply
identically. Load this file into each agent's prompt alongside the PR inputs.

## Goal first — grade against what the PR is FOR

The review is graded against what the PR was meant to do, not against the diff in
isolation. A PR exists to close issues that stated a requirement. Two questions lead,
and every other finding cascades from them:

1. **Is this solving the correct problem?** — the one the closed issues actually posed,
   framed correctly. A technically clean implementation of the wrong problem, or of a
   narrower problem than the issue described, fails here regardless of code quality.
2. **Is the architecture of the solution sound in principle?** — is the shape the
   simple correct one, or does it only work by accumulating patches, special-cases, and
   guards around a design that was wrong from the start?

The **intent pass** (`review-intent`, first in the pipeline) sets this frame from the
deterministically-fetched PR description + closed-issue text (`pr-intent.md`): the goal,
the architecturally-correct shape, the invariants a sound design guarantees, and a
verdict — Achieves it / Partial / Drifted. Every downstream agent and the synthesis read
that frame and grade through it; the postable body's overview opens with it. Specific
invariants (e.g. transport-equivalence — A2A/MCP/REST/ADK cannot differ in behavior) are
instances of question 2, not the headline. When the design is unsound, the call-to-action
is to reconsider the approach — not another guard, AST check, or allowlist entry.

## Scope

Review ONLY what this PR's diff changes. You may grep the checked-out tree at the PR
head to find SIBLING instances of a pattern the diff introduces
(fix-the-cited-site / skip-the-sibling), but do not report pre-existing issues
unrelated to the diff.

## Severity — one fix tier, no "nice to have"

Every finding is a **Should fix**: a defect or an architectural smell in code THIS PR
introduces or touches. There is no optional-polish tier — "how cheap or minor it
looks" is NEVER grounds to demote, because agentic development makes the fix a prompt
plus some thought, not a manual slog. The words "blocking", "non-blocking",
"critical", "minor", and "nice to have" MUST NOT appear in postable output.

Anything real but NOT this PR's job (pre-existing untouched code you happened to
notice, a genuinely separate architectural boundary) is context for the
"Notes / prior-review follow-ups" section — stated as out-of-scope WITH THE REASON,
never as an optional fix the author may skip. Pure preference/bikeshedding with no
defect and no convention violation is not raised at all.

The Should-fix test: (1) does the diff introduce or touch it? AND (2) is it a defect
or a smell? Both yes → Should fix. (1) no → a one-line out-of-scope Note, not a
demand. (2) no → drop it entirely. The line is scope + is-it-a-smell, not importance.

## A tracking issue does not launder an in-scope smell

"Accepted-deferred to #NNNN", "tracked as a follow-up", or "the maintainer said
later" is NOT a reason to move a duplication / missing-type / missing-coverage finding
out of Should fix when the diff INTRODUCES OR TOUCHES it. Deferral is legitimate ONLY
for a genuinely separate architectural boundary whose work lives outside this diff —
never for duplication the PR just added (a hand-rolled bypass copied a fourth time is
still a Should fix even if #NNNN exists), and never for "the harness / entry point /
infra doesn't exist yet": MISSING INFRA IS A REASON TO BUILD IT, not to defer the
smell. If you catch yourself writing "accepted-deferred duplication" or "deferred to
#NNNN" for something the diff changed, it is a Should fix — move it back.

Equally: never SOFTEN a DRY or in-scope smell to "optional" or "as follow-up" in the
first place. Softening it means it never gets fixed (authors act on Should-fix and
little else), and a later Should-fix re-raise then reads as bar-moving. It is
Should-fix from first sighting.

## An out-of-scope deferral needs a real, author-owned ticket — and you must verify it

Once an item is genuinely out of scope (a separate architectural boundary), parking it
is legitimate ONLY when a GitHub issue (a) exists and is OPEN, and (b) is ASSIGNED to
the PR author. Filing and self-assigning the follow-up is the author's obligation. And
you must CHECK, never trust the number: for every #NNNN a Note cites as the deferral
home (in this review or quoted from prior-comments), run
`gh issue view <NNNN> --json number,state,assignees,title`. If the issue does not
exist, is closed, or has no assignee, the deferral is NOT established — the Note's call
to action becomes "file a follow-up issue and self-assign it" naming the exact scope,
and if the item is in-scope by the scope+smell test it stays a Should fix regardless.

## Architectural smells are always Should-fix when in scope

Each diagnosed TO ITS ROOT (not just the symptom line), with the recommended fix
targeting that root so the author corrects the design choice, not only the flagged
line:

- **DRY / duplication** — the "extracted a helper, replaced one of N call sites, left
  the rest" shape and any semantically-equivalent copy. Root: the missing or misplaced
  abstraction. Agentic dev makes copy-paste cheap and silent drift the default failure
  mode. Hand-rolling or re-implementing what an existing helper or sibling already does
  is the SAME smell even when no text was copied — and it is a Should fix especially
  when THIS PR introduces the divergent second path (the drift is now on the diff). The
  fix is easy — use the existing helper — so "it's just a small inline check / a
  one-off" never demotes it.
- **Type safety** — `Any`/`object`/`dict` where a concrete type exists, missing
  annotations on NEW signatures, stringly-typed data. Root: a missing type contract. A
  bare `Any` (or `object`) on a value whose shape is known is ITSELF the smell, never
  polish to wave through: it says either more than one shape reaches this point (then
  name the union) or the annotation was never followed through (then finish it). It is
  a signal of a poorly-pinned-down solution — sometimes genuinely justified for an open
  value, but then say why; absent that, it is a Should fix, not a nit.
  `dict[str, Any]` IS NOT THE TARGET — it is the same missing-contract smell one notch
  up: it still gives callers no key/value checking. When a helper returns a structured
  payload with known keys, the fix is a CONCRETE type — a `TypedDict`, a Pydantic
  model, or a dataclass naming the actual fields — not a widen-to-`dict[str, Any]`
  half-step. Only fall back to `dict[str, Any]` for a genuinely open/heterogeneous
  mapping (arbitrary user JSON), and say why.
  **When the shape is one the AdCP protocol DEFINES, the concrete type is the AdCP
  model.** This project has a model for every protocol shape, so a protocol payload is
  returned as that model — extended if it needs fields the SDK lacks — never as a
  `TypedDict` or a local dataclass restating a wire object. `TypedDict`/dataclass stay
  correct for genuinely INTERNAL shapes with no protocol counterpart (tooling config,
  test-harness records, CI parse results); do not force a model there.
- **Layer / boundary** — `model_dump()` or dict-coercion in business logic (models
  stay models until the serialization boundary; a function that accepts dict-OR-model
  signals a boundary in the wrong place), cross-layer imports (e.g. `src/services`
  importing `src/admin`), logic in the wrong layer. Root: the misplaced boundary or
  inverted dependency direction — name it, and fix the boundary, not the symptom.
- **Consistency** — convention-introduced-then-violated, wrong/nonexistent symbol
  citation, one contract forked per-transport.

## A partial sweep is a REJECT, not a re-raise

When the remedy is "route the call sites through the seam", the finding is not closed
until EVERY in-PR call site is routed. Enumerate them explicitly — file:line for each —
and state the count, so "done" is checkable rather than asserted. A round that extracts
the helper and converts one of six call sites has not addressed the finding; it has
split it across rounds and grown the diff while doing so.

This is the single most expensive pattern in this repo. Measured on the 2026-08-18/19
rounds: PRs grow 2–27× between their first review and their current head (#1698: 4
files/64 lines → 33 files/1,762; #1665: 4/156 → 16/4,032), because each round lands a
partial sweep that re-raises next round and adds surface on the way. A COMPLETE sweep
grows the diff once and ends the finding; a partial sweep grows it every round forever.

So: never write a finding that accepts the partial state. Say how many sites there are,
name them, and require the full set. If the author's response converted a subset, that
is NOT progress to be credited — it is the same finding, still open, and it leads the
next round's section. Out-of-PR call sites remain out of scope (a follow-up issue is
correct for those); every site the diff already touches is in scope and must be done here.

## A guard that cannot fail is not coverage

A new test, assertion, or structural guard earns its place only if it FAILS when the
behavior it claims to grade is removed. Fifteen guards, half of which pass against a
reverted implementation, are not safety — they are surface that must be maintained,
reviewed, and kept honest forever.

For every guard the diff adds, the review asks: what edit makes this red? If the answer
is "none", or the assertion restates a constant the same module computes, or the
scenario passes with the value set to something absurd, that is a Should fix — the guard
is vacuous and must either be re-expressed on the observable it claims to grade or
deleted. Prefer deleting over weakening: a suite that lies about its coverage is worse
than a smaller honest one.

Vacuity is a REVIEW-TIME check, not a suggestion to the author: demonstrate it. Cite the
mutation that leaves the guard green (e.g. "this passes with `budget=5000.0`", "this
asserts the code it just read off the response"). A vacuity claim without a named
mutation is not a finding.

## A smell is a symptom — diagnose the disease, then prescribe the correct design

The point of the review is not to count copy-pastes. Every smell above is a SIGN that
some design choice — pre-existing or introduced by this PR — made the wrong thing the
path of least resistance. Stopping at "extract a helper" / "add an assertion" /
"annotate this" treats the symptom and leaves the disease. For each cluster of smells,
name the upstream design fault, say whether it is pre-existing (the PR inherited and
extended it) or introduced (the PR created the divergent path), and prescribe how it
SHOULD be built — the abstraction, boundary, type, or standard that makes the whole
cluster collapse to one correct path. Fifteen hand-rolled wrappers are one design
finding, not fifteen chores. This is the `review-architecture` lens, and it runs LAST,
over the other eight reviews' findings as its symptom set, so the diagnosis is directed.

Two diseases recur in this codebase; recognize them on sight:
- **The test never crossed the wire.** A response field graded by `model_dump()` on an
  in-memory object — or by a mock-heavy `_impl` unit test — is not proof of wire
  behavior. A real MCP / A2A / REST call returns a JSON envelope you verify with the
  wire helper (`assert_wire_error` / the wire-success equivalent). `model_dump()`-in-a-
  test is the smell; the disease is a test that bypasses the transport boundary. The
  fix is to grade the envelope through the wire across ALL FOUR transports — not to add
  another in-memory field check. Single-transport grading ("the harness only exists for
  a2a") is a reason to BUILD the harness across four, never to accept grading one.
- **Serialization by hand instead of at the boundary.** A REST (or any transport)
  response assembled field-by-field is the smell; the disease is a bypassed standard
  boundary. The correct design returns the declared AdCP response MODEL and lets the
  transport edge serialize it once, uniformly — hand-assembly forks the contract per
  call site and drifts from the schema. Prescribe returning the model at the business
  boundary; serialize once at the edge.

## Rank the remedy: make it unrepresentable before you guard it or test it

Once you have named the disease, you have to prescribe a cure, and cures are not equal.
Prefer them in this order, and say in the review which rung you are prescribing and why
you did not reach a higher one:

1. **Make the wrong state unrepresentable.** The code cannot express the defect, so it
   cannot ship. A concrete type instead of `dict[str, Any]`; a constructor that requires
   the field; a single registration path that cannot be used without the guard; an
   enum or a `NewType` instead of a bare `str`; one owning module so a second copy has
   nowhere to live. Nothing to remember, nothing to run.
2. **Make it fail at build time.** It is representable, but mypy, a lint rule, or an
   import ban rejects it before review.
3. **Make it fail at test time.** A structural guard, a ratchet, a wired scenario. This
   catches the defect after it has been written, on every future contributor, forever.
4. **Write it down.** A convention in a doc or a review comment. The weakest rung: it
   depends on someone reading it and remembering.

**This ordering is how we currently measure good architecture here.** It is not yet an
invariant — the codebase legitimately uses both design-level and guard-level enforcement,
and the reviewer's job is to say which one a given property deserves, not to pretend the
question is settled.

What this changes about your prescriptions:

- **Before prescribing a guard, a ratchet, or a test, ask whether the property could be
  designed out instead.** If it could, the guard is the second-best answer and you should
  say so: prescribe the design change as the fix, and the guard only as the interim step
  or the backstop for what the design genuinely cannot reach.
- **A guard over a property that types could have owned is a design finding, not a
  testing win.** "Add a structural guard that every tenant-scoped route carries the
  membership decorator" is rung 3 for something rung 1 can hold: a registration seam or a
  blueprint-level hook where a route without enforcement cannot be registered at all.
  Prescribe the seam; keep the guard as the backstop for the routes that predate it.
- **Do not ask for tests to compensate for a shape that should not exist.** Demanding
  coverage of every branch of an untyped field bag is treating the symptom. The fix is
  named parameters with real types; the tests that survive are the ones about behavior,
  not about the shape.
- **Rung 3 remains mandatory where it is genuinely the top reachable rung.** Behavior
  that crosses a wire, talks to a database, or depends on a running system cannot be
  made unrepresentable by types. For those, the testing bar below stands unchanged and
  is not negotiable — this section never licenses shipping unverified behavior.
- **When you prescribe a lower rung, say why the higher one is out of reach.** One clause
  is enough: "types cannot express 'this route was registered with a decorator', so the
  guard is the backstop". That sentence is what tells the author the reviewer looked.

The failure mode this section exists to stop: a review that answers every problem with
"add a test and a guard" and never asks whether the problem could have been made
impossible. Guards accumulate, need maintenance, and go stale. A type that makes the bug
unrepresentable is free forever.

## Prior history

Read the prior-comments file first. It serves three purposes, in this order.

**1. Answer what the author asked.** Find every question the author put to a reviewer
that was never answered — "would you be comfortable with...", "do you consider this a
blocker", "please let me know if..." — and answer it at the TOP of the review, before any
finding. An author waiting on a ruling is blocked by the reviewer, not by their own code.
If they corrected a previous review and were right, confirm it in the same place.

**2. Never re-raise a resolved point,** and credit the real fixes. If a prior round's
defect is genuinely closed, say so plainly before asking for more.

**3. Mark the re-raise, but do not narrate the history.** A point a maintainer raised
earlier that is STILL unaddressed LEADS its section AND carries the marker
"↩ raised <date>, still open" on its heading. Keep the marker: it is a fact, and it is the
respectful way to say that the homework was not done — it lets the record make the point
so you never have to make it about the person. An item on its third or later appearance may
say so once, because at that point the count itself is the signal.

What is banned is the NARRATION around it. One compact marker per item, and nothing more:
no recap of what each prior round said, no chain of every date it has appeared, no
re-litigating a point in the body of the item, no second mention of the round count in the
prose after the marker has already carried it. The author is reading for what to do now.
The full round-by-round record belongs in `full-findings.md`, which the maintainer reads
and the author does not.

If YOU previously softened, deferred, or misdiagnosed an item, own it in your own name in
the review's "On our side" section — "I told you to delete the autouse fixture; that alone
changes nothing, because ..." — and then state the current standard. Correct it once,
plainly, and move on; do not re-litigate it at each item.

The one exception is the round COUNT itself, when it has become the finding — see the
split rule below. That is one sentence in "### Scope", not a per-item marker.

## A PR that has absorbed eight review rounds needs a SPLIT, not a ninth round

Count the prior rounds: entries in the prior-comments file (`[COMMENTED]` /
`[CHANGES_REQUESTED]` / `[APPROVED]`) submitted by someone OTHER than the PR author.
At EIGHT or more, the round count is itself a finding, and the review must say so.

A PR that has taken eight rounds is not converging. Each round grades a larger diff
than the last, new smells enter as fast as old ones retire, and the thing the closed
issues actually asked for stays unshipped behind work nobody asked for. Re-raising the
same items a ninth time does not break that loop; it feeds it.

Say it ONCE, at the TOP of the body, before `### Should fix`, as a short **Scope**
block. `review-intent.md` is the authority for where the line falls — it already names
what the issues REQUIRED, which is exactly the split:

- **The part that ships the goal.** Name the specific files and behaviors on the
  critical path to what the closed issues required, plus the findings that gate them.
  This is what stays and merges.
- **The part that should be a follow-up.** Name what is in the diff but NOT required by
  those issues — the opportunistic refactors, adjacent cleanups, and scope that accreted
  across rounds. Recommend carving it into a follow-up PR against a NEW issue, and say
  what that issue should require.

Give the split a concrete shape: which paths or commits move, and what the reduced diff
becomes. "Consider splitting this" is not actionable. "The goal needs only
`src/x/listing.py` plus the BDD wiring; move the `_scheduler_base` refactor
(`src/services/_scheduler_base.py`, `tests/unit/test_tmp_health_scheduler.py`) to a
follow-up" is.

**This does not relax any bar on the code that REMAINS.** It is a recommendation about
the scope of the DIFF, not a new deferral channel. A finding does NOT become deferrable
by being assigned to the follow-up half: carving code out removes the code AND its
findings together, in the same push — it never leaves the code in place with the finding
parked against a someday-PR. If the author declines the split and keeps the scope, the
full Should-fix list stands unchanged. The Scope block appears IN ADDITION to the
diagnosis, never as a substitute for it, and never as a reason to soften an item to
"follow-up material". See "A tracking issue does not launder an in-scope smell".

Below eight rounds, do not raise this. A PR on round 3 is converging normally and the
suggestion reads as noise.

## Decision provenance — citations and version pins are required, not nits

A grounding citation records WHICH version / spec / source a decision was verified
against. Re-citing it to the pinned version is REQUIRED hygiene, never a nit. When a
change is grounded against a superseded-but-equivalent ref (e.g. cited `3.1.0-beta.3`
while the repo pins `3.1.1`), the equivalence does not excuse the stale citation:
re-cite to the pinned `3.1.x` dist path so the next reader — human or agent — can see
the decision was checked against the PIN, not a superseded beta. The payoff is entirely
future: whoever picks this up inherits WHY the call holds and against what. That makes
it a Should fix. This is decision-provenance, distinct from cosmetic comment tidiness —
a renamed-symbol comment carrying no decision content is not what this covers.

## Testing bar

First ask the ranking question above: can this property be made unrepresentable, or
caught at build time, instead of tested? If yes, prescribe that and say so. What follows
applies to everything that survives it — behavior that crosses a wire, touches a
database, or depends on a running system, which no type can hold. For that, the bar
below is not negotiable.

Missing test coverage for changed behavior is a Should fix. Unit tests are NOT accepted
as proof of functionality. BDD scenarios — wired, executing, across all four transports
— are the verification bar. A behavior change pinned only by mock-heavy `_impl` unit
tests while its BDD scenario is dormant (no steps / auto-xfailed / unregistered /
shadowed) is a Should fix.

The BDD grounding contract: the scenario says WHAT (Given/When/Then are transport-blind
— never name a2a/mcp/rest, never touch wire shapes); the env says HOW per transport
(`call_via` → `TransportResult`; setup via env methods like `realize_e2e`;
`dispatch_request` is the SOLE writer of `ctx["result"]`/`wire_response`/
`wire_error_envelope`); the guarded helpers say whether it's really on the wire
(`assert_wire_error(code, ...)` for errors — recovery defaults to the pinned enum;
`wire_field`/`wire_dict` for success — they raise loudly instead of a silent
`model_dump()` fallback that only proves model self-consistency); and
`make check-dormant` says whether it ran at all (`"No harness wired"` = it auto-xfailed
and never executed). A step that hand-rolls envelope extraction, hand-stashes ctx, or
asserts via `model_dump()` is a Should fix.

## Ratchets

Guards (structural-guard tests, duplication baseline, xfail/obligation registries) are
the code-quality mechanism. Allowlists may only SHRINK; any growth is a Should fix,
resolved in-PR, never deferred with FIXME.

These rules govern the guards that EXIST. Proposing a NEW one is a separate decision, and
the ranking section above governs it: a guard is rung 3, so before recommending one, ask
whether the property could be made unrepresentable or caught at build time instead. A
guard is the right answer when the property genuinely cannot be encoded — "this route was
registered with a decorator", "no module outside this package defines address policy",
"this scenario actually executed" — and the wrong answer when a type, a constructor, or a
single registration seam could have made the defect impossible. When you do prescribe a
new guard over a designable property, prescribe the design as the fix and the guard as
the backstop for what predates it, and say which is which. Every guard is a permanent
maintenance obligation on everyone who comes after; a shape that cannot express the bug
costs nothing to keep.

NEVER recommend GROWING an xfail / e2e-internal allowlist to "document" a false-green.
When a scenario false-greens on a transport because its Then-steps assert on IN-PROCESS
state the wire path can't observe (`env.mock[...].call_count`, a service's private
`_circuit_breakers[...]` / counters, any object the Docker/HTTP path never sees), the
defect is the assertion, not the missing allowlist entry. Registering the tag in an
`*_E2E_*_INTERNAL_TAGS` / xfail set so the e2e variant is `xfail(strict=False)` GROWS a
ratchet (self-contradiction with the shrink-only rule) AND hides the gap. The Should
fix is to RE-EXPRESS the Then on transport-observable signals — what the buyer/webhook
server actually receives, a wire field, an emitted status — so the same scenario
genuinely exercises the LIVE path on every transport and the in-process peeking is
deleted.

## Project facts (override generic heuristics)

- **The database and the ORM are TRUSTED — do not prescribe defensive structure against
  them.** Never raise a finding whose remedy is to guard the project's own schema from
  itself: revalidating rows on read, introducing a DTO / frozen-record boundary so ORM
  detachment becomes "impossible by construction", or handling states the schema and its
  constraints already exclude. If the data model permits something it should not, the fix
  is a correct migration and the right constraint — which is the fix anyway — not runtime
  paranoia. Defensive layers buy dead code plus another artifact to keep in step with the
  model, and they are not the reviewer's ask.
  This does NOT excuse two things that only look similar:
  (a) genuinely OPERATIONAL states the DB cannot constrain — a credential that no longer
      decrypts after a key rotation, external input, a network or clock failure. Those are
      real and stay Should fix.
  (b) error-handling BLAST RADIUS. Isolating a per-item failure to that item is a
      statement about the unit of work, not about distrusting the data; "one bad row
      aborts the whole batch" remains a Should fix, and the fix is to handle the failure
      per item, never to add a validation layer over the model.
- **Using the SDK is CORRECT — it is the intended source for protocol types and
  vocabularies. Where the SDK and the pinned schema disagree, the SCHEMA wins — but
  reconcile by EXTENDING what the SDK ships, never by restating it.** Inherit the SDK's
  model (the `Library*` alias convention), or read its bundled schema tree at
  `adcp/_schemas/<major.minor>/`, which is the single upstream pin. Do NOT prescribe a
  separately vendored schema tree, a hand-listed enum union, or any second copy of an
  upstream artifact: two pins drift silently and the drift is invisible until something
  ships wrong. A finding whose remedy is "vendor the schema" or "hand-list the values"
  is prescribing the defect; the remedy is to read the SDK's own tree and extend it.
- Generated `BR-*.feature` files CAN be edited locally. Generation merges SEMANTICALLY,
  so local edits SURVIVE regeneration. A local edit to a generated feature file — even
  one carrying a `# DO NOT EDIT` header — is NOT a finding and will NOT "silently
  revert". Do not flag it. The only scenario concern is whether the scenario MATCHES the
  pinned AdCP schema (divergence needs a version-cited correction); location (generated
  vs local file) is irrelevant.
- When citing the AdCP spec, cite the pinned version (per `docs/adcp-spec-version.md` in
  the target repo) with its dist path — never a bare commit hash.
