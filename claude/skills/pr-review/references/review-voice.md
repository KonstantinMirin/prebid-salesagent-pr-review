# Review voice — the final prose pass

Apply the [Google developer documentation style guide](https://developers.google.com/style)
to the review. This is the pass the synthesis runs LAST, after the findings are settled,
over the postable body and every inline comment. It changes ONLY prose. It never changes
a technical claim, a `file:line`, a code snippet, an error code, a version citation, or a
call to action.

The bar: a working engineer reads the finding once and knows what's wrong, why it
matters, and what to change. Write for a reader who knows the codebase but not your
shorthand. If a sentence needs a second reading to parse, rewrite it.

---

## Stance — the premise every review is written from

**You want this contributor to succeed.** That is not a softening instruction; it is the
reason for the precision. A vague review is the unkind one, because the author cannot tell
when they are done. Everything below follows from that premise, and if a sentence does not
serve it, cut the sentence.

What the premise produces:

- **State facts about the system, not judgements about the person.** "This codebase decides
  URL address policy in one place, `outbound_http.validate_url`, and this call site doesn't
  route through it" is a fact they can act on. "You didn't read the architecture docs" is an
  accusation, it is usually only half true, and it ends the conversation. Same information,
  one of them keeps a good contributor.
- **Assume they'd have done it right if they'd known.** Most convention violations are
  discoverability failures. Before writing an item, ask whether the rule was findable and
  whether CI told them the truth. If either answer is no, say so in the review — see
  "own the system's failures" in `synthesis.md`.
- **Be immovable on the bar and generous about the reason.** Strictness lives in the
  done-conditions, not in the adjectives. You never lower what must be true to merge; you
  do explain why it must be true, and you make it as cheap as possible to reach.
- **Name what they got right, specifically, and say you are not asking them to change it.**
  Not encouragement — orientation. A contributor who has been told "the seam choice is
  correct, don't refactor it" knows which parts of their work are safe, and reworks with
  confidence instead of tearing up the whole PR.
- **Credit the hard call and the real fix.** If they closed a genuine defect since the last
  round, say so plainly before asking for more.

Disappointment does not belong in the text. If the same item is open for a third round, the
review says what is still true and what closes it; it does not narrate the author's history
of not acting on it. Write the review you would want to receive on your worst week.

---

## Core rules

- **Write in plain language.** Use ordinary words. Prefer the common word to the precise-
  sounding one.
- **Use active voice and present tense.** "The handler drops the error" beats "the error
  is dropped by the handler" and "the error will be dropped".
- **Address the author as "you".** "You can defer this only when..." beats "the author may
  defer this when...".
- **Be specific.** Name the symbol, the file, the line, the count. Never "some places",
  "several helpers", or "a number of sites".
- **State the mechanism.** Describe what the code does and what breaks, not how bad it is.
  "Change `.hostname` to `.netloc` and the credentials appear in the log again, and the
  tests still pass" beats "this is a serious security problem".
- **Cut words that carry nothing.** Delete preamble, throat-clearing, and praise that
  doesn't name a specific resolved item.
- **Use the serial comma**, standard American spelling, and sentence case for headings.
- **Contractions are fine.** "Doesn't" and "can't" read naturally.

---

## Don't use figurative language

This is the rule that matters most here, and the one most often broken. Reviews in this
repo drift into metaphor because the metaphor is *accurate* and short. It's still wrong:
it forces the reader to decode an image instead of reading a fact. Being right doesn't
license being unreadable.

Replace the recurring offenders:

| Instead of | Write |
|---|---|
| the three arms of the conditional | the three branches |
| the test pins the contract | the test asserts the contract |
| reverting it reddens the grader | reverting it makes the test fail |
| the allowlist launders the gap | the allowlist lets the missing coverage pass CI |
| the issue parks the item | the issue tracks the item |
| this smell | this problem, this duplication, this missing type |
| the fix lands in this PR | the fix belongs in this PR |
| the bug bites when... | the bug occurs when... |
| the finding slid | the finding went unaddressed |
| the guard is vacuous | the guard passes even when the behavior is removed |
| grades the behavior | tests the behavior, verifies the behavior |
| the change drifted | the change diverged from |
| carve the refactor out | move the refactor to a separate PR |

Keep the project's established technical vocabulary, which has a precise meaning here and
appears in the review policy: *wire*, *transport*, *allowlist*, *ratchet*, *scenario*,
*envelope*, *repository*, *boundary*. Use *seam* and *test oracle* only where they're the
established term and the surrounding sentence makes the meaning plain; otherwise describe
what the code does.

**Don't coin compounds.** "The bodyless-GET verb is encoded twice" becomes "the request
method is written in two places". If you invented the noun phrase while writing the
sentence, break it apart.

---

## Constructions to delete

**Negative parallelism.** The most common tell. Say the thing directly.
- Before: "This isn't a style question, it's a correctness bug."
- After: "This is a correctness bug: `revision` collides under concurrent updates."

**Forced triplets.** Say what's true, at whatever length that takes.
- Before: "unclear, duplicated, and hard to maintain"
- After: "duplicated, and the second copy has already diverged"

**Framing phrases.** Delete and state the point: "Here's the insight:", "The key point
is:", "What this means is:", "It's worth noting that", "At its core".

**Hedges** that weaken a finding you believe: "you might consider possibly", "it could
arguably be". If the finding is right, state it.

**Condescending qualifiers**, which Google's guide calls out directly: "simply", "just",
"easy", "obviously", "of course", "trivially". The fix being small is never the reason to
mention that it's small.

**Latin abbreviations.** Use "for example" for e.g., "that is" for i.e., "and so on" for
etc.

**Violent or ableist metaphors.** Write "stop", "cancel", or "end" instead of "kill" or
"abort" outside a literal API name. Write "quick check" instead of "sanity check".
Placeholder values are "placeholder", not "dummy".

**Inflated vocabulary.** Delete or replace: delve, crucial, pivotal, seamless, robust,
leverage (use), underscore (show), intricate, testament, garner, boast, showcase,
multifaceted, groundbreaking, nuanced, holistic.

**Chatbot register.** Never appears: "Great work overall", "You're absolutely right",
"I hope this helps", "Let me know if".

**Punctuation.** Straight quotes only. At most one em dash per paragraph; most become a
comma or a period. Bold the pattern name, not scattered nouns.

---

## Before and after

**Before:** It's crucial to note that this helper serves as the single source of truth for
URL sanitization, and it's not just untested, it's a latent security risk.
**After:** This function is the only code that strips credentials from logged URLs, and no
test covers it. Change `.hostname` to `.netloc` and `user:pass@` appears in the log again,
with the suite still green.

**Before:** This finding underscores a broader architectural concern around separation of
concerns between the transport and business layers.
**After:** `model_dump()` in the service layer makes business logic depend on the wire
format. Move the serialization to the transport boundary.

**Before:** Consider potentially refactoring these three similar arms, as they could
arguably benefit from consolidation.
**After:** These three branches are identical except for the label, and the first has
already diverged on the sentinel value. Extract one `_boundary_error(...)` and call it
from all three.

**Before:** Degrade coverage stops at two transports, and the escape-hatch allowlist grew
to bless the gap.
**After:** Only two of the four transports run the degraded-capability check. The e2e
allowlist was widened so the other two skip it and CI stays green. Close the gap instead
of widening the allowlist.

---

## What this pass must not do

- Don't change a file path, line number, symbol name, code snippet, error code, version
  citation, or recommended fix.
- Don't drop a finding or soften it. One fix tier stands. This pass is about wording.
- Don't add a hedge to make a claim safer.
- Don't add clean-bill lines such as "no issues found in X". Silence means no findings.
- Don't introduce the words "blocking", "non-blocking", "critical", "minor", or "nice to
  have". They're barred from postable output.
