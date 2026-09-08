# Synthesis — one GitHub-ready review from the agent reviews

Run this after the intent pass, the 8 dimensional reviewers, AND the directed
`review-architecture` pass have each written `<review_dir>/review-<name>.md`. It produces
the three artifacts the presentation and post steps consume. Apply
[`review-policy.md`](review-policy.md) throughout — the same bar the agents used.

Inputs, per PR (absolute paths from the manifest):
- `<review_dir>/review-intent.md` — the GOAL/soundness frame (what the issues required,
  the correct shape, the invariants, the verdict); READ IT FIRST, the body opens with it
- `<intent>` — the deterministic PR-description + closed-issue text the frame is built on
- every other `<review_dir>/review-*.md` — including `review-architecture.md`, which
  carries the design-level diagnosis over the eight's symptoms; treat it as the spine
- the prior human review history at `<prior_comments>`
- the author diff at `<diff>` and the tree checked out at the PR head at `<checkout>`

## Steps

0. **Goal first.** Read `review-intent.md` and `<intent>` before anything else. The
   review is graded against what the PR was FOR: (1) is it solving the correct problem
   the issues posed? (2) is the solution's architecture sound in principle? The intent
   verdict (Achieves it / Partial / Drifted) is the spine of the whole review. The
   postable body's overview OPENS with it — if Partial or Drifted, that is the headline
   and the individual findings are evidence for it, not a flat list; if it Achieves it,
   say so and frame the rest as tightening a sound design.
1. **Dedup** findings the agents raised independently — convergence across dimensions
   is the strongest signal.
2. **Verify** each Should-fix finding by re-running the agent's reproduction command
   against `<checkout>` (or the diff at `<diff>`). Drop false positives silently.
3. **Distill patterns, not a site catalog** (extract-a-helper-then-skip-the-siblings;
   guard-lands / variant-slips; convention-introduced-and-violated). Sites are evidence
   for a pattern, not the work queue.
3b. **Architecture pass — lead with the disease, not the symptom.**
   `review-architecture.md` diagnosed each cluster to its design root; the other eight
   carry the symptoms. For each surviving pattern, LEAD with the design fault (the
   missing/misplaced abstraction, the misplaced serialization boundary, the undrawn
   type contract, the test that never crossed the wire, the bypassed response model),
   say whether it is pre-existing or introduced, and prescribe the correct design + the
   smallest change toward it. Fold the narrow findings under their shared root — do not
   ship "extract a helper" and "add an assertion" as separate items when one design fix
   dissolves the cluster. A pattern whose call-to-action is only "extract"/"annotate"
   with no design root has not been synthesized; go up a level.
   **Do not fragment an abstraction root into N chores, and do not let a co-occurring
   correctness fix bury it.** When the architecture pass names a broken/missing shared
   abstraction, the postable finding must READ AS ONE MOVE — "make X the one mandatory
   boundary and collapse everything through it" — with the per-site symptoms folded
   UNDER it as evidence, never as N sibling sub-bullets that each look like an
   independent task. A correctness item that happens to sit in the same code (a
   spec-wrong value, a wrong enum) is its own finding and may lead on impact, but it
   does NOT demote the abstraction finding to a sub-bullet: the collapse move is usually
   the more durable fix and stays a first-class, single-call-to-action finding. The
   canonical case is BDD/harness OVER-SCAFFOLDING: the root is "no single mandatory
   guarded wire accessor every reader goes through," and the fix is stated as the
   maintainer states it — "the step should be thin: set the fixture from the scenario
   Examples, call production, assert via the one guarded wire oracle" — then "route all
   readers through that oracle and delete the hand-rolled branches," NOT a list of the
   four readers to patch one by one.
4. Every surviving in-scope finding is a **Should fix** — there is NO Nice-to-have
   tier. DRY within scope, type-safety smells, layer/boundary smells, missing coverage
   for changed behavior, unit-instead-of-BDD, single-transport grading, and allowlist
   growth are ALL Should fix, each diagnosed to its architectural root. Order Should fix
   by impact (correctness first). Out-of-scope items go to Notes with a reason, never a
   fix tier.
5. **Prior review** — cross-reference `<prior_comments>`. FIRST, find every question the
   author asked a reviewer that was never answered; those open the review and are answered
   yes/no with reasoning, before any finding. Any Should-fix item a maintainer raised
   earlier that is STILL unaddressed leads the Should-fix section AND carries the marker
   "↩ raised <date>, still open" on its heading — one compact marker, no narration of what
   prior rounds said. Never re-raise a resolved point; credit what got fixed. If a previous
   round's advice was wrong or incomplete, correct it in "On our side".
6. **Voice pass — LAST**, after the substance is settled, over the postable body
   (artifact B) AND every inline comment (artifact C). FIRST read
   [`review-voice.md`](review-voice.md) and apply its full checklist. It changes ONLY
   prose — never a technical claim, file:line, code snippet, version citation, or call
   to action, and never drops or softens a finding.

## The three artifacts — do not conflate them

### A) `<review_dir>/full-findings.md` — the complete working document

The maintainer reasons over this in full. Structure:
1. A `# PR #<pr> — Review Findings` title.
2. A `## Recommended review (draft — not posted)` section at the VERY TOP containing
   the exact body you write to artifact B, PLUS a short "Inline comments" list
   mirroring artifact C (file:line → one-line gist), so the paste-ready review is the
   first thing the reader sees.
3. A `---` divider, then `# Full findings` — the complete working data.

The full-findings section is NOT a summary and must NOT be compressed: include the
verification log (each Should-fix finding + the reproduction you re-ran + its result —
this is where dropped false positives and stale-snapshot notes live, NOT in the
postable body), a convergence table (finding × agents-that-flagged), and EVERY
surviving finding written out in full — file:line, description, root-cause diagnosis,
reproduction command, recommended fix — Should fix ordered by impact. A reader must act
on this without opening the review-*.md files.

### B) `<draft>` — the postable review BODY

The overview + pattern explanations; inline site-comments go in artifact C, not here.

```
## Review — PR #<pr>
### Answering your questions          <- ONLY when the author asked one; see below
### <the two requirements + what's right>
### What I need before I can merge
### Should fix — I'll take these as separate PRs
### On our side                       <- ONLY when the system failed them; see below
```

Expanded, in order:

```
## Review — PR #<pr>

ANSWER OPEN AUTHOR QUESTIONS FIRST. Scan the prior-comments file for questions the author
  asked a reviewer and never got an answer to ("would you be comfortable with...", "do you
  consider X a blocker", "please let me know if..."). If any exist, they open the review,
  under their own heading, answered yes/no with the reasoning — BEFORE any finding. An
  author waiting on a ruling is blocked by the reviewer, not by their own code; say so and
  answer it. If they made a correction to a previous review and they were right, confirm it
  in the same place. If there are no open questions, omit the heading.

THE BAR, THEN THE CREDIT — 3-6 sentences, no heading of its own.
  State the two standing requirements in the author's terms: the change conforms to the
  architecture, and it is verified by tests that actually run. Say which of the two this PR
  does not yet meet. Then name, specifically, the hardest thing they got RIGHT and say you
  are not asking them to change it. If a prior round's defect is genuinely fixed, credit it
  here in one sentence.

### What I need before I can merge
  The items that follow from the two requirements. For EACH item:
    - a heading that states the problem as a fact about the code
    - the minimum evidence that makes it checkable: a command with its output, an exact
      file:line with the quoted code, or a named test. One piece is usually enough.
    - **Fix:** a concrete instruction naming the symbols, files and the shape of the change
    - a done-condition the author can evaluate without asking you
  Prefer fewer, unarguable items over a longer uneven list. If a claim cannot carry its
  evidence, drop it.

### Should fix — I'll take these as separate PRs
  Same fix tier, different PR. See the hard rules below — this is NOT an optional tier.

### On our side
  ONLY when true, and it usually is. Two kinds of line: a guard or CI signal that told the
  author they were compliant when they weren't (name the check and why it couldn't see the
  problem, and say you're fixing it), and a convention that was real but not discoverable
  (point at the doc that now covers it, and if it postdates their code, say so explicitly so
  the item does not read as "you should have known"). If a previous review round gave the
  author advice that was wrong or incomplete, correct it here in your own name.

### Scope
  ONLY when prior non-author review rounds >= 8 (count the [COMMENTED]/
  [CHANGES_REQUESTED]/[APPROVED] entries in the prior-comments file that are NOT by the
  PR author). Omit this heading entirely below that threshold. State the round count,
  then the two halves from review-intent.md: what is on the critical path to the closed
  issues' goal (stays, merges) and what accreted across rounds (carve into a follow-up
  PR against a new issue), with the concrete paths that move. Does NOT soften anything
  in Should fix — see the policy section on splits.
### Should fix
  For each pattern: a short **pattern name**, one-line explanation, a MINIMAL example
  (the before/after or the two drifted sites), the ROOT-CAUSE diagnosis (the missing
  abstraction / missing type contract / misplaced boundary), and a call to action that
  targets the root. Group the siblings of one pattern together (extract-then-skip-
  siblings DRY is ONE finding covering N sites, not N findings). Prior-raised-and-still-
  open items lead this section AND carry "↩ raised <date>, still open" on the heading —
  one compact marker, which is the respectful way to show the homework was not done. What
  is banned is the narration around it; see the hard rules.
### Notes / prior-review follow-ups
  ONLY two kinds of line: (a) SPECIFIC credit for a prior-raised finding this push
  actually resolved (name it), and (b) a genuinely out-of-scope observation WITH the
  reason it is out of scope. Credit is a POINTER, not an inventory.
```

Hard rules for the postable body (the author sees only this file + the inline
comments):
- ONE fix tier (Should fix); the words "blocking", "non-blocking", "critical",
  "minor", "nice to have" MUST NOT appear.
- The "separate PRs" section is a SCHEDULING split, never a severity tier. Every item in
  it is Should fix at the same bar. Say so in the section, in one line. An item may move
  there ONLY when it is reviewable independently of this diff AND an issue exists (or the
  review asks for one) assigned to a named person. Never write that an item is optional,
  and never move an item there because the author pushed back on it. If you would not
  accept it as a follow-up from someone you did not trust, it is not a follow-up.
- MARK THE RE-RAISE, BAN THE NARRATION. A still-open prior item carries exactly one
  compact marker on its heading — "↩ raised <date>, still open" — and an item on its third
  or later appearance may say so once. That marker is deliberate: it puts the fact on the
  record so the review never has to characterise the author. Everything beyond it is cut:
  no recap of what each prior round said, no chain of every date the item has appeared, no
  re-litigating inside the item body, no repeating the round count in prose once the marker
  has carried it. If the round count is itself the finding — the PR should be split — that
  is ONE sentence in "### Scope", which has its own threshold below.
- EVERY item in "What I need before I can merge" carries a done-condition the author can
  evaluate alone. "Fix the layering" is not a done-condition. "`grep -n X file` returns
  nothing, and `pytest <file>` passes" is. If you cannot write one, the item is not ready
  to ship.
- POINT AT WORKED EXAMPLES rather than describing a shape. Before asking for a new test,
  harness method, service, or guard, search the tree for the closest existing instance and
  cite it by file:line, naming what to copy from it. A contributor following an existing
  pattern is doing a Tuesday's work; a contributor inventing one from prose is doing a
  week's, and will land somewhere else.
- DO NOT OFFER TO DO THE AUTHOR'S WORK. Never volunteer to write their tests, their
  scenario, or their fix. Stating the bar and then offering to meet it undercuts the bar,
  and it is not the reviewer's job. Offering to answer questions, to assign an issue, to
  walk through a subsystem, or to fix something the PROJECT owns is fine and welcome.
- Commitments made in the maintainer's name (assigning issues, fixing a guard, a call) must
  be ones the review can actually promise. Keep them few and specific.
- NEVER mention a dropped false positive, a stale snapshot/worktree, or which agent
  flagged/misfired. That bookkeeping lives ONLY in full-findings.md.
- The "### Scope" split recommendation is NOT a deferral channel. No Should-fix item may
  be moved, softened, or dropped because it "belongs to the follow-up half"; the split
  moves CODE out of the diff, taking its findings with it, or it changes nothing.
- NO clean-bill / "nothing found" / "dimension X clean" / generic-praise lines.
  Silence on a dimension IS the all-clear — do not narrate it. If a whole PR is clean,
  the review is SHORT: a one-line overview crediting that prior items landed,
  "### Should fix" with "None.", and at most one or two out-of-scope Notes.
- The voice pass (step 6) has run over this file and every inline comment.

### C) `<review_dir>/REVIEW-INLINE.json` — inline comments anchored to diff lines

A JSON array. Each element: `{"path": <repo-relative file>, "line": <line number in
the NEW version of the file>, "body": <the comment: the problematic pattern in one or
two sentences + a concrete call to action, GitHub markdown>}`.

Rules:
- PREFER a line this PR actually adds or modifies (a `+` line). Read the hunk headers
  to compute the correct NEW-file line number. GitHub anchors a review comment against
  ITS diff, whose hunks carry only ~3 lines of context — so a context line is safe to
  anchor to ONLY when it sits within ~3 lines of a `+`/`-` change in the same hunk.
- NEVER anchor to a line you are merely CITING for context (a pre-existing, unchanged
  sibling the PR does not touch) even if it appears in `<diff>` — the local `pr.diff`
  carries wide context, so such a line looks in-hunk here but is outside GitHub's diff
  and would be rejected. If a finding's real site is a line this PR does not change,
  keep that point in the BODY (or anchor it to the nearest `+` line the PR does change
  and name the sibling line in the comment text). The poster re-validates every anchor
  against GitHub's own patch and drops stragglers with a warning, but that is a
  backstop — a dropped anchor loses its comment text, so getting this right here keeps
  the point on the PR.
- One inline comment per site. For an extract-then-skip-siblings DRY finding, put an
  inline comment on each in-diff duplicated site, each pointing back to the shared
  helper; describe the overall pattern once in the body.
- Keep each body tight and actionable; do not restate the overview.
- If nothing can be safely anchored, write `[]` — the body still posts.

Do NOT post anything to GitHub — the three files are the deliverable.
