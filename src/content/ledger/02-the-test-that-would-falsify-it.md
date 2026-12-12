# The Test That Would Falsify It

**Date:** December 2026
**Status:** Pre-registered. Written before the test is run.
**Version:** Test v1

---

## The risk, stated once

The checking is easy. The normalisation is not.

Turning a sentence like *"she took the coast road and reached Caesarea before the
feast"* into `TRAVEL(Antioch, Caesarea, road, 2 days)` is where this thread lives or
dies. If it costs a human more effort than reading for continuity by hand, the tool
has negative value, and no amount of elegant constraint solving rescues it.

Everything else in this wiki is downstream of this paragraph.

## The test

**One page. One script. A stopwatch. No software.**

1. Choose one page of a produced script — not a draft, not my own writing.
2. Normalise it by hand into the assertions in doc 01.
3. Time only the normalisation. Not the reading, not the deciding.
4. Record: assertions extracted, assertions *ambiguous*, assertions *not extractable*.
5. Repeat on a second page from a different kind of scene — one action, one dialogue.

Two pages, not twenty. If it fails on two, it fails.

## The pass mark

| Median time per page | Verdict |
|---|---|
| **under 8 minutes** | Strong. Build the checker. |
| **8–15 minutes** | Marginal. Build it **only** for the invariants that need no normalisation. |
| **over 15 minutes** | Fail. Close the thread, write the negative result in doc 04. |

The 15-minute line was set in doc 00 before this document existed
and is not negotiable. The 8-minute line is the point at which the tool is clearly
worth its own cost rather than merely not-absurd.

## My prediction

*To be written before running the test, and left unedited afterwards.*

- Action-heavy scene: ______ minutes
- Dialogue-heavy scene: ______ minutes
- Which invariant is easiest to extract: ______
- Which is impossible to extract: ______

If I write this after the test, the test is worthless. This section is deliberately
left blank until the day it is run — filling it in later is the failure this
convention exists to prevent.

## What I expect to go wrong

Recorded now, so I can check whether the failure was anticipated or was a surprise.
A surprise is more informative than a confirmed worry.

1. **Most sentences will not normalise at all.** Prose is mostly not about physics.
   If a page yields three assertions, the checker has almost nothing to check.
2. **The interesting claims will be the vague ones.** "They travelled for days" is
   checkable as an interval and useless as a constraint.
3. **Continuity is often established across scenes, not within them.** A single-page
   test may understate the value, which means the test may be too harsh — and I will
   be tempted to explain away a failure. I should not.

Point 3 is the one that would let me cheat. The defence is the second page being from
a *different* part of the script, so at least one continuity relation must cross.

## The cheap wedge, if the test is marginal

If normalisation is real work, the thread does not die — it narrows to the invariants
that need no extraction:

- **CI-I4 (identity)**: pure lexical scan over the script. "Yeshua" vs "Jesus",
  name drift, title drift. No model, no geography, no time.
- **CI-I5 (objects), partially**: an object that is *explicitly* destroyed in scene 2
  and *explicitly* present in scene 7 is a string-matching problem before it is a
  semantic one.

A name-and-edition linter is unglamorous, buildable in a weekend, and immediately
useful to anyone adapting a text across editions. It is a worse product than the full
idea and a better first step, because it tests the *report format* — the thing a user
actually experiences — without paying the normalisation tax.

If the test comes back marginal, this is the thread, and the ambitious version is
parked, not abandoned.

## What would make me disbelieve a good result

- If I chose the page because I already knew what was in it.
- If I counted "normalised" generously, accepting assertions I could not defend.
- If the timing excluded the rereading and reconsidering, which is most of the work.

A good result obtained by any of those three is not a result. The point of writing
this down is that I will want to obtain a good result.
