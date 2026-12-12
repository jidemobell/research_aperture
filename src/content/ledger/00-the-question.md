# The Question

**Date:** December 2026
**Status:** Framing. Nothing here is tested.

---

## Where this came from

I was building a game whose whole rule is that the world is not permitted to lie.
Then I noticed the rule was not about games at all.

A script — any script, for a game, a film, a documentary — is a sequence of factual
claims about a world that does not exist yet. *She was in Caesarea on the third day.
He had not yet heard the name. The sword broke in the second act.* Each claim is a
constraint on everything around it. Each constraint is checkable.

And almost none of them are checked.

This connects to the same instinct as *The Dataset Is a Claim*: the artefact is not
the interesting part; the interesting part is whether anyone can say what it actually
asserts.

## The gap, stated plainly

| Tool | Checks | Does not check |
|---|---|---|
| Fountain, Final Draft **[observed]** | format and pagination | whether the events are possible |
| Yarn Spinner **[observed]** | dialogue logic, variable types | geography, time, objects |
| Perseus linter **[observed]** | content pitfalls and lint rules | agreement between two scenes |
| Script supervisor **[observed]** | everything | anything, at scale |
| Story-time extraction **[proposed]** | order of narrated events | travel feasibility, knowledge, objects |

The gap is not that nobody thinks about continuity. The gap is that continuity lives
in a **human role** and not in a **model**. Other engineering disciplines promoted
their checklists into compilers a long time ago.

## The claim, in one paragraph

Most of a script's physical claims can be reduced to a small set of relations — who
is where, when, holding what, knowing what. Those relations can be constrained. A
violation is a defect that does not depend on taste, and therefore can be reported
without the tool having an opinion. If that is true, continuity becomes an
engineering problem rather than a craft skill, and the only open question is whether
the reduction is cheap enough to be worth making.

## Why this is not an NLP project

Because the failure mode of an extraction model is exactly the failure mode this tool
exists to catch: plausible, fluent, and wrong.

If the normaliser can invent an assertion, the checker will certify a scene that was
never checked. That is worse than useless. So the working assumption is
**human-assisted normalisation**: the tool proposes, the writer confirms, and
anything unconfirmed is reported as unchecked.

This also means the thread can be progressed with a text editor and a stopwatch,
which is the point.

## What would make me abandon this

Stated before any document below is written, so it cannot be revised later:

1. If a page of script takes more than **15 minutes** to normalise by hand, the
   economics fail and the thread closes. See doc 02.
2. If the invariant set needs a full model of belief to be useful, it is a research
   programme, not a tool.
3. If real scripts assert too little to constrain — unreliable narrators, deliberate
   ambiguity — the checker will report intent as error, which is a design failure
   rather than a bug.

## Open question I have not answered

Who is this for?

A writer will not voluntarily run a checker that tells them their third act is
impossible. A producer will. That suggests the buyer is not the author, which changes
the tool's shape: it becomes something a script *passes through* before it is bought,
not something an author opens.

I do not know yet whether that is the right shape, or a worse one.
