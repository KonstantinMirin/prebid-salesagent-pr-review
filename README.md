# A standard for reviewing a pull request, and tooling that applies it

This repository is two things, in order of importance.

**A written reviewing standard.** What counts as a finding, how severity is decided,
how a symptom is traced to the design fault under it, how a remedy is ranked, and the
stance and prose a review is written in. It is plain Markdown, it names its reasons, and
it is useful whether you review by hand or with help. This is the part worth taking.

**Tooling that applies that standard to one pull request you have chosen.** It prepares
the diff, the PR's stated goal, and the prior review history; reads the change through
ten passes; and produces a draft review rendered as a local HTML page. You read the
findings in full and approve the review. It posts nothing on its own.

## Scope, deliberately

**One PR, named by you.** There is no discovery, no queue, no bucket list, and no way to
ask this tooling what to review next. That is a design choice, not an omission.

Deciding a change deserves your attention, reading the reasoning, and putting your name
on the result are the parts of reviewing that carry the judgement. Those stay with you.
What the machinery contributes is thoroughness and consistency: it applies the same
written bar from several angles every time, and it does not get bored on the eighth
file. It never chooses what to look at, and nothing it writes reaches a contributor
until you have read it and said so.

## The standard

| Document | What it fixes |
|---|---|
| [`review-policy.md`](claude/skills/pr-review/references/review-policy.md) | The bar. Goal-first grading, one fix tier, ranking the remedy, prior history, deferral hygiene, ratchets |
| [`review-voice.md`](claude/skills/pr-review/references/review-voice.md) | The stance and the prose. Plain language, no metaphor, no hedges |
| [`synthesis.md`](claude/skills/pr-review/references/synthesis.md) | The contract for the review a contributor actually reads |

Four ideas do most of the work:

**Grade against what the PR is for.** The first question is whether the change achieves
the goal its issues stated, by a sound approach — not whether some line has a bug. A PR
that patches an unsound design is DRIFTED even when every line is defensible.

**One fix tier.** "Should fix", and nothing softer. The line is scope and
is-it-a-smell, not importance. An optional tier is where real findings go to be ignored.

**A smell is a symptom — diagnose the disease.** Fifteen copy-pastes are one design
finding, not fifteen chores. Name the choice that made the wrong thing the path of least
resistance, and prescribe the shape that removes it.

**Rank the remedy.** Make the wrong state unrepresentable — a real type, a constructor
that requires the field, one registration seam — before you reach for a build-time
check, a guard, or a test. A guard over a property that types could have owned is a
design finding, not a testing win. Guards accumulate and go stale; a shape that cannot
express the bug is free forever. (This never licenses unverified behaviour: anything
crossing a wire or a database still needs real tests.)

And one premise underneath all of it: **you want the contributor to succeed, and
precision is how you help them.** A vague review is the unkind one, because the author
cannot tell when they are done. Strictness lives in the done-conditions, not in the
adjectives.

## Contents

```
bin/pr-review                        # prepare inputs for one PR; post the review you approved
bin/pr-review-artifact               # deterministic HTML assembler
claude/agents/review-*.md            # the ten reading passes
claude/skills/pr-review/SKILL.md     # /pr-review — the one-command surface
claude/skills/pr-review/references/  # review-policy.md, synthesis.md, review-voice.md
```

The ten passes: `review-intent` runs first and establishes what the PR is FOR. Then
eight dimensions in parallel — `review-dry`, `review-testing`, `review-python-practices`,
`review-consistency`, `review-layering` (general), plus `review-adcp-grounding`,
`review-bdd-grounding`, `review-ratchet-allowlists` (salesagent/AdCP-specific). Then
`review-architecture` runs last, reading the other eight as its symptom set and
diagnosing the design fault under them. A synthesis step dedups, verifies each finding
against the checked-out code, and writes the draft.

It **operates on** whatever git repo you run it in but is **not part of** any project —
it installs by symlink and leaves no footprint in the repo it reviews.

## Install

```bash
./install.sh          # symlinks bin/* -> ~/.local/bin, claude/agents + skills -> ~/.claude/*
```

Ensure `~/.local/bin` is on your `PATH`, and use [Claude Code](https://claude.com/claude-code)
so the skill and agents resolve. Editing a file here updates the live install (symlinks
point back at this repo, the source of truth).

## Use

From inside the target GitHub repo (the driver derives `owner/repo` from the remote):

```bash
pr-review prepare <PR>            # one PR number; refuses CONFLICTING with a reason
# then, in Claude Code:
/pr-review <PR>                   # the ten passes + synthesis; draft-only
pr-review artifact --open         # build and open the local review page — read this
pr-review post <PR> --preview     # show the exact GitHub payload, post nothing
pr-review post <PR>               # post it
```

### Where things go (never in the target repo)

- **Worktree:** `<worktree-base>/<repo>-pr<NNNN>` — base chosen at install (default
  `~/projects`), overridable with `PR_REVIEW_WT_BASE`. Reset to the exact PR head the
  diff was built from; disposable, local scratch is not preserved.
- **Review outputs:** `~/.local/state/pr-review/<owner>-<repo>/…` —
  `full-findings.md`, `DRAFT-COMMENT.md`, `REVIEW-INLINE.json`, `review-artifact.html`.

Override with `PR_REVIEW_REPO`, `PR_REVIEW_HOME`, `PR_REVIEW_WT_BASE`,
`PR_REVIEW_INCLUDE_CONFLICTING=1`.

## License

[MIT](LICENSE). If you build on or redistribute a derivative, please cite this
repository as attribution — see [`NOTICE`](NOTICE).
