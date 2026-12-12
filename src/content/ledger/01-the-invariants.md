# The Invariants

**Date:** December 2026
**Status:** Specification. Frozen before any extractor exists.
**Version:** Invariants v1

---

## Why this document is short

Because the constraint set is the product, and a long one is a sign I have not
decided what matters.

Six invariants. Each is independently falsifiable, each has a failure I can name in
one line, and none of them requires an opinion about whether a scene is *good*.

## The model

```
Person ──at──► Place ──distance──► Place
  │                                  │
  ├──alive during──► Interval        └──mode: walk | horse | ship | rail
  ├──knows──► Fact (learned at some Event)
  └──holds──► Object (until destroyed)

Scene ──asserts──► Claim ──normalised to──► Assertion
```

A **claim** is one sentence of the script. An **assertion** is that sentence reduced
to a tuple the checker can use:

| Assertion | Meaning |
|---|---|
| `AT(person, place, t)` | present at a place during an interval |
| `TRAVEL(from, to, mode, duration)` | the script's own claim about a journey |
| `ALIVE(person, t)` | alive at a time |
| `EXISTS(text, t)` | a work exists and may be quoted |
| `HOLDS(person, object, t)` | possession |
| `KNOWS(person, fact, t)` | knowledge, *learned* at an event |

Everything the checker does is derived from those six.

## The six invariants

### CI-I1 — Travel time

`duration ≥ shortest plausible path at the declared mode`

Fails when a character crosses a region in hours that the road cannot cover.

This is the invariant everyone thinks of first, and it is the one that needs the most
data: coordinates, modes, speeds. It is also the one most likely to be *wrong in the
world* rather than in the script, which makes it the least trustworthy.

### CI-I2 — Lifespan

`ALIVE(person, t)` must hold for every action attributed to that person.

Fails when someone acts outside their attested life. Needs two dates per person, and
a tolerance: most periods are ranges, not instants.

### CI-I3 — Citation

`EXISTS(text, t)` must hold before any quotation of that text.

Fails when a character quotes something not yet written. This is a **date
comparison** and needs no geography at all — which makes it a good second test case.

### CI-I4 — Identity

Names, titles and spellings must be consistent within the declared edition.

Fails when "Yeshua" and "Jesus" appear in the same scene, or a character's title
changes without a reason in the world.

**This one is lexical.** It needs no normalisation, no geography and no model of
time. It is the cheapest possible proof that the whole idea produces a usable
diagnostic, and it is deliberately kept in the set for that reason.

### CI-I5 — Object continuity

A destroyed or lost object cannot reappear unaccounted for.

Fails when the broken sword is whole two scenes later. Needs a notion of *destroyed*
and *reacquired*, which is where this invariant gets expensive.

### CI-I6 — Knowledge flow

`KNOWS(person, fact, t)` must be preceded by an event that could have told them.

Fails when the detective names a suspect nobody mentioned to him.

This is the invariant worth the paper. It is **epistemic** — information flow through
a story — and it is the class of error audiences notice most and tools check least.
It is also the one most likely to be unsolvable (§7 of the README's abandonment
conditions), because a full model of belief is a research programme.

## The output

Not a red squiggle. A page a producer can hand to a writer.

```
scene-04-caesarea.md
  x CI-I1  line 41  Jerusalem -> Caesarea in 6h (minimum 2.5d by road)
  x CI-I3  line 22  quotes a psalm not composed until after the exile
  x CI-I6  line 58  Marta names the informant; no scene tells her
  ! CI-I4  line 60  "Yeshua" and "Jesus" in the same scene
  - CI-I2  unchecked: birth year for Yusuf not declared
```

Four symbols, and the fourth is the important one:

| Symbol | Meaning |
|---|---|
| `x` | invariant violated |
| `!` | internally inconsistent — not a rule violation, but two claims disagree |
| `-` | **not checked, because the data is missing** |

The `-` is not a courtesy. A checker that silently passes on absent data is the most
dangerous artefact in this whole design, because it converts *"I didn't look"* into
*"it's fine."*

## What is deliberately not in the set

| Not checked | Because |
|---|---|
| Emotional continuity | Not checkable without an opinion |
| Whether a character *would* do something | That is criticism, not verification |
| Plot holes in the causal sense | Requires understanding intent |
| Real-world historical accuracy | A different product; this checks internal consistency |

The limit of the tool is exactly the limit of these four lines, and saying so is what
makes the rest credible.

## Open question

Should `!` and `x` be different symbols at all?

`x` means "the world says no". `!` means "two claims disagree, and I cannot tell
which is wrong". The second is a *conflict report*, and a conflict report may be more
useful than a verdict — because it can be raised without the tool needing ground
truth for a place or a date.

If that is true, CI-I4 and part of CI-I5 can be checked with **no external data at
all**, which would make the first version much cheaper than this document implies.
