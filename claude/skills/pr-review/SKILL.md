---
name: pr-review
description: >
  Review one pull request thoroughly against a written standard. Prepares the PR's
  diff, intent and prior review history, reads it through ten passes (an intent pass,
  eight dimensional reviewers, and an architecture pass), and synthesizes a draft
  review you read in full and approve before anything is posted. Drives one PR that
  you name. Use for "review PR 1234", "do a proper review of this PR".
args: "<PR>  (exactly one pull request number)"
---

# PR review

You have chosen a pull request to review. This skill helps you read it properly: it
prepares the inputs, applies a written reviewing standard from several angles, and
produces a draft you edit and approve. It posts nothing on its own.

**The standard is the point.** [`references/review-policy.md`](references/review-policy.md)
is the bar every finding is graded against, [`references/review-voice.md`](references/review-voice.md)
is the stance and the prose the review is written in, and
[`references/synthesis.md`](references/synthesis.md) is the contract for the postable
body. They are the transferable part of this repository and are worth reading on their
own, whether or not you use the machinery below. Edit them to tune the review — the
skill directory is symlinked into `~/.claude/skills`, so changes take effect with no
re-install.

**Scope, deliberately.** One PR, named by you. There is no discovery, no queue, and no
way to ask this tool what to review next. Reviewing is a judgement you make about a
change you chose to look at; the machinery helps you be thorough and consistent, and it
never decides what deserves your attention or what gets said.

## 1. Prepare the inputs

```bash
pr-review prepare <PR>
```

Prints and saves a `manifest.json` with the author diff, changed files, prior human
review comments, the deterministically-fetched **intent** (`pr-intent.md` — the PR
description plus the full text of every issue it closes, i.e. what the PR is FOR), and
a sibling worktree at `<worktree-base>/<repo>-pr<NNNN>` on branch `pr-<NNNN>-review`
(base configurable at install, default `~/projects`, overridable with
`PR_REVIEW_WT_BASE`). Read the worktree's real path from the manifest's `checkout`
field rather than reconstructing it.

The review passes grep that worktree, so `prepare` brings it to the **exact PR head the
diff was built from** — fast-forward on a lag, hard-reset on a divergence (the old HEAD
stays recoverable via `git reflog`). Worktree ≡ diff scope is one snapshot: the review
passes must NOT re-fetch or reset, or the tree drifts newer than the diff being graded.

A PR that GitHub reports as CONFLICTING is refused with a printed reason — its
three-dot diff will shift once the author rebases. Override with
`PR_REVIEW_INCLUDE_CONFLICTING=1` when you want the architectural read anyway and
accept that line anchors may move.

## 2. Read the PR

Four stages, in order. Every prompt below includes the full text of
`references/review-policy.md` plus the PR inputs from the manifest (`intent`, `diff`,
`changed_files`, `checkout`, `prior_comments`).

**Stage 0 — intent.** Spawn ONE `review-intent` agent: "You run FIRST. Read
`pr-intent.md` (the PR and the full text of every issue it closes). Read your own agent
definition. Establish the frame: what the issues REQUIRED, the architecturally-correct
shape of that solution, the invariants a sound design guarantees, and a verdict — does
the PR ACHIEVE the goal, is it PARTIAL, or has it DRIFTED into patching an unsound
approach? Write to `<review_dir>/review-intent.md`; final message is a one-line status
only." Everything downstream is graded against this frame.

**Stage 1 — the eight dimensions, in parallel.** In a SINGLE message, spawn all eight
via the Task tool: "FIRST read `review-intent.md` and `pr-intent.md` — grade against
what the PR is FOR. Then read your own agent definition for your dimension's checklist
and finding format, apply it to the diff, read the prior-comments file, and write your
findings to `<review_dir>/review-<name>.md`. Do not modify any source file; your final
message is a one-line status only."

| agent | dimension |
|---|---|
| `review-dry` | logic duplication / missing abstraction |
| `review-testing` | test quality — behaviour vs mock theatre |
| `review-python-practices` | Pythonic idioms, Pydantic, SQLAlchemy 2.0, async |
| `review-consistency` | naming, error/response shape, convention drift |
| `review-layering` | transport vs business vs repository vs adapter boundaries |
| `review-adcp-grounding` | protocol-behaviour changes cite the pinned AdCP spec |
| `review-ratchet-allowlists` | structural-guard / duplication / xfail allowlists only shrink |
| `review-bdd-grounding` | behaviour graded by wired BDD across all four transports |

**Stage 2 — architecture (directed).** Once the eight `review-*.md` exist, spawn ONE
`review-architecture` agent: "You run LAST. Read every `<review_dir>/review-*.md` as
your symptom set FIRST, then the diff and tree. Read your own agent definition for the
format and the two canonical diseases. Group the findings into clusters that share one
design root; for each, name the design fault (pre-existing or introduced), rank the
remedy, prescribe the correct architecture and the smallest change toward it, and fold
the narrow symptoms under it. Write to `<review_dir>/review-architecture.md`." This is
the smell-as-symptom lens: it turns "fifteen copy-pastes" into "this design choice is
wrong, here is the correct one".

**Stage 3 — synthesize.** Spawn ONE synthesis agent whose prompt is the full text of
`references/synthesis.md` plus the same PR inputs. It treats `review-architecture.md`
as the spine, dedups, verifies each finding against the checkout, distills patterns,
runs the voice pass over `references/review-voice.md` LAST, and writes
`full-findings.md` (the complete working document), `DRAFT-COMMENT.md` (the postable
body) and `REVIEW-INLINE.json` (inline comments anchored to diff lines). It never posts.

To re-format an existing review after editing `synthesis.md` or the voice guide, re-run
Stage 3 alone over the `review-*.md` already on disk.

## The bar, in one line

**ONE fix tier — Should fix — no "nice to have".** Scope and is-it-a-smell, not
importance. DRY, type-safety (`Any`/`dict` where a concrete type exists), layer and
boundary violations, missing coverage, and single-transport grading are all Should fix,
each diagnosed to its architectural root. Never soften an in-scope smell to "optional"
or defer it behind an unverified issue number. Wired BDD across all four transports is
the verification bar; unit tests are not functional proof. Guard allowlists may only
shrink.

**Rank the remedy before prescribing it.** Make the wrong state unrepresentable — a real
type, a constructor that requires the field, one registration seam — before you reach
for a build-time check, a guard, or a test. A guard over a property that types could
have owned is a design finding, not a testing win. This never licenses unverified
behaviour: anything crossing a wire or a database still needs the four-transport bar.

**The review is written from one premise: you want this contributor to succeed**, and
precision is how you help them. Open by answering any question the author asked and
never got an answer to. State the bar as two requirements — conforms to the
architecture, verified by tests that actually run — then name what they got RIGHT and
say you are not asking them to change it. Every item carries a **Fix:** and a
done-condition they can evaluate alone, and cites the closest existing example in the
tree to copy rather than describing a shape. Where a guard told them they were
compliant, or a convention was real but undiscoverable, say so in the review's own "On
our side" section — those are the project's failures, not theirs. Never offer to write
their tests or their fix. A maintainer's still-unaddressed prior item leads its section
and carries one compact "↩ raised \<date\>, still open" marker; the fact does the work,
so the review never has to characterise the author.

The full text is `references/review-policy.md` and `references/review-voice.md`; do not
restate a shorter, drifting copy.

## 3. Read it, then post it

**Presentation is a script, not a vibe.** Build the artifact and read it:

```bash
pr-review artifact --open
```

`pr-review-artifact` renders ONE self-contained local HTML file from the manifest plus
`DRAFT-COMMENT.md` / `REVIEW-INLINE.json` / `full-findings.md`: the postable comment,
the inline comments, and the full findings. **This is the review you are accountable
for** — read the complete findings here, not a summary of them. Edit the body or the
inline JSON and re-run `pr-review artifact` to regenerate; same input, same page.

Then preview the exact payload, and post it as ONE GitHub review (body plus inline
comments at the cited diff lines; anchors are validated against the diff, out-of-diff
ones dropped with a warning):

```bash
pr-review post <PR> --preview   # show body + inline anchors, post nothing
pr-review post <PR>             # post the review
```

Nothing reaches GitHub until you have read the draft and said so.

## Cleanup

Prune the driver-owned checkout when you are done:

```bash
pr-review clean
```
