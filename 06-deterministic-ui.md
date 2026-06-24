# Deterministic UI: Conformance to an Authored Canon

*An essay from a personal engineering lab — the thinking, not the tooling.*

The first time I let an agent build a screen for me, I was delighted. It read a
vague sentence — "a page to review pending items and approve or reject each one" —
and produced something plausible: buttons in the right places, a table, an empty
state. The second was fine too. By the eighth it was undeniable: I had eight
screens and four different ideas of what my application looked like. Two used
cards, two used tables, one invented a "danger" colour that appeared nowhere else,
one put the primary action on the left, the rest on the right. Each screen, alone,
was defensible. Together they were not an application. They were eight strangers
wearing the same logo.

This paper is about why that happens, and what I now believe you build instead.
The short version: **an agent that freestyles UI drifts, because it has nothing
to be faithful to.** The fix is not a better prompt or a stricter model. It is to
make every surface trace to an *authored specification* and a *shared design
canon*, and to run a loop that verifies **conformance** to them — agreement with a
thing you wrote down on purpose.

I also want to mark a distinction I got wrong early and now treat as load-bearing:
**conformance to an authored spec is a different problem from equivalence to a
prior system.** Conflating them corrupts both. I'll come back to it.

---

## Why freestyle drifts

The drift isn't a defect in the model. It's structural. Each generation is an
independent act of taste: the agent has no memory of the decisions it made on the
last screen and no obligation to honour them on the next, so it re-decides
everything, every time, from a prior that is plausible-on-average and consistent
with nothing in particular. Statelessness plus plausibility equals drift. You can
lower the temperature; you cannot turn the *re-deciding* off, because the
information that would stop it — *what did we already commit to?* — was never given
to it.

There's a second, subtler failure pure visual review never catches. An agent
optimising for "looks fine" will reliably produce a screen that looks fine and is
**the wrong screen for the job** — a beautiful settings page when the user's task
was to recover from an error. The pixels pass; the *job* fails. Staring at a
screenshot can't surface this, because the screenshot has no opinion about what the
user came to do. The information needed to catch it lives upstream of rendering
entirely — in a description of who the user is and what they're trying to do — and
if that doesn't exist, the defect is invisible by construction.

So the problem is two-headed — **inconsistency** (every surface its own dialect)
and **untraceability** (no way to ask "does this screen do the job it's for?",
because the job was never written down) — and a better generator fixes neither.
Both are missing-contract problems.

---

## The contract: an authored spec per surface, plus a shared canon

The contract has two halves that do different work.

**The per-surface spec — what this screen is *for*.** Before a screen is built, I
want a durable, version-controlled description of the user's journey through it:
the goal, the actor, the ordered steps of the main success path, and — the part
everyone skips — the *extensions*, the alternate and error paths exhaustively
listed. A use-case shape forces the author to enumerate what can go wrong, not just
the happy line. A neutral example: *approve-or-reject-a-pending-item* has a main
scenario (open the queue, read an item's details, decide, confirm) plus extensions
for *the item was already actioned by someone else*, *the details fail to load*,
*the user lacks permission for this class of item*. Each step carries what the user
needs to **see** in order to **decide** there. The screen is derived *from* this,
not invented alongside it.

One thing I learned the hard way: model the **objects** before the screens — the
domain's nouns, their attributes, what you can do to them, how they relate. Author
that once, up front, or the agent invents a slightly different data shape on every
screen and the drift turns structural. Objects first, then journeys over those
objects, then screens derived from the journeys.

**The shared canon — how every screen should *look and behave*.** The
cross-cutting half: the component vocabulary, spacing and colour discipline,
accessibility and performance floors, the rule that "danger" means one thing
rendered one way everywhere. The canon is what stops the eight-strangers problem.
Crucially it is not a mood board — it resolves to **named components and
variants**, so a generated value is never a raw hex code or an ad-hoc pixel; it's
*the* button, *the* destructive variant. Constrained vocabulary is the consistency
engine; a free vocabulary re-drifts on every round.

Together: the spec says *what this surface must accomplish*; the canon says *what
every surface must look and feel like*. **Both are written by a human on purpose**
— and that authorship is the whole point. The agent's job is no longer to have
taste. It's to be faithful.

---

## The reconcile loop

With a contract in hand, the build stops being "generate and admire" and becomes a
loop with a verdict:

```
   authored spec ──┐
                   ├──▶ derive ──▶ build ──▶ VERIFY ──▶ coverage
   shared canon ───┘                  ▲    conformance     │
                                      └──── revise ◀───────┘
                                            (until PASS or escalate)
```

- **Derive** the intended screen from the spec: which steps, objects, decisions,
  and states (loading, empty, error, success — all of them, because the spec
  enumerated them).
- **Build** it against the canon's component vocabulary.
- **Verify conformance** — the move that makes it deterministic. Verification is
  not "does an LLM think this is pretty?" It's a set of checks against the two
  contracts: *measured* facts (accessibility violations, render correctness,
  performance against the floor, no console or network errors) plus a *judged* fit
  against the spec (does the screen let the user complete the journey's steps, in
  order, with the information each decision needs?). A failed measurement is not a
  matter of taste. A journey step with no screen to complete it is not a matter of
  taste.
- **Coverage** is the headline metric — the fraction of authored journey steps
  that trace to a built, passing screen. *Every surface must trace to a spec entry,
  and every spec step must trace to a surface.* That bidirectional invariant kills
  untraceability: a screen with no journey behind it is dead UI to delete; a step
  with no screen is a gap to fill. The application is "done" not when it looks
  finished but when coverage is complete. "Does our UI cover what the user actually
  does?" goes from a hand-wave to a percentage.

The loop revises on a failed verdict and re-checks, up to a bound, then passes or
escalates. The verdict is a structured object, not a vibe — which gates passed,
which steps complete, the coverage before and after, the decision — so you can
audit it and diff it across runs. That's what I mean by *deterministic UI*: not
that the pixels are identical run to run, but that the **acceptance criterion is
explicit, written down, and checkable.** The screen is correct iff it conforms to
the spec and the canon, and "correct" is something the system decides, not
something I have to feel.

---

## Conformance is not equivalence

Here is the distinction I promised — the one I see people, past me included,
collapse most often. Two situations both look like "render a UI and judge it,"
and they ask categorically different questions:

| | **Conformance** (this paper) | **Equivalence** (a different problem) |
|---|---|---|
| Situation | Greenfield — build a surface that doesn't exist yet | Replacement — rebuild a system that already runs |
| Judged against | an **authored spec** + a **canon** — intent you wrote | the **observed behaviour** of the system being replaced — fact |
| Ground truth | **what you decided it should do** | **what the old thing actually does** |
| Question | does the build match the spec? | is the rebuild 1:1 with the original? |
| Direction | forward (generative) | backward (parity / regression) |

The ground truth is the whole difference. **Conformance is faithfulness to
intent; equivalence is faithfulness to fact.** You *cannot* equivalence-check a
net-new screen — there is nothing for it to be equivalent *to*. And you *should
not* conformance-check a replacement against a hand-written spec: the truth of a
replacement isn't your description of the old system, it's the old system itself,
warts included, and any spec you write is a lossy summary that quietly blesses
regressions.

I've written separately about proving equivalence by running old and new in
parallel and diffing their behaviour; I won't re-derive it. The point here is the
boundary: **use conformance when you're authoring intent into existence; use
equivalence when you're preserving a fact that already exists.** The only time
both apply is a migration that also adds new surfaces — and even then you keep them
as two separate checks in sequence, never fused into one fuzzy "is it good?"
judgement. They answer different questions with different ground truths.

---

## The honest hard part: getting a generator to actually converge

I won't pretend the loop is a solved machine. The genuinely difficult engineering
is **convergence** — getting the build to settle onto the canon instead of
wandering. A naive loop oscillates: round one fixes the spacing and breaks the
colour; round two fixes the colour and the spacing comes back. The fix-lists
overlap; the agent chases its own tail; nothing converges, because each revision is
again an independent act that doesn't honour the last. I had to make the loop a
state machine — detect **diminishing returns** (two near-zero rounds, stop),
**oscillation** (fix-lists overlap, or the output cycles A→B→A, stop), and
**regression** (this round scored worse, revert and escalate); freeze a known-good
before each fix; and cap the rounds, because "loop until perfect" burns a budget on
a screen that was never going to converge.

The other hard part is knowing when to stop *trying* and escalate. Some residue is
irreducibly human — whether a screen reads well under time pressure, whether the
brief was even correct — and the loop must escalate rather than fake a verdict. A
system that always returns PASS isn't verifying anything; it's flattering you.

---

## What I'm learning in the lab

A few honest things, first-person, from building this rather than theorising:

- **The spec is harder to author than the screen is to generate.** Generation is
  cheap now; writing down what the screen is *for*, with all its error paths, is
  the work — and the work I most want to skip. Almost every "the agent built the
  wrong thing" moment traces back to a spec I didn't write, not a model that failed.
- **A catalog of one is not a catalog.** I over-built early, demanding full
  journey specs for a single happy-path screen. That's ceremony, not rigour. The
  contract should scale *down*: one use-case when there's one job, formal coverage
  tracking only once there are enough surfaces that I can't hold them in my head.
  The spec is a leading constraint, not a trailing record nobody reads.
- **Constrained vocabulary did more for consistency than any judge.** Forcing
  every generated value to resolve to a named component variant was the
  highest-leverage move — you can't drift far inside a small vocabulary. Most of my
  "quality" problem was really a "too many degrees of freedom" problem.
- **Coverage reframed "done."** I stopped asking "does this look finished?" and
  started asking "what's our coverage?" — and the orphan screens and unbuilt steps
  hiding in plain sight became a list. A number you can't argue with is worth a
  great deal when the alternative is taste.
- **I conflated conformance and equivalence, and it cost me.** One judge for both
  was mediocre at greenfield and unsafe at replacement. Splitting them — different
  ground truth, different check, never merged — made each one actually work.

I'm building a reference implementation as I go. It's in-progress and not something
I'm pointing anyone at — the thinking is, correctly, ahead of the code.

---

## Where this goes

I think most teams letting agents build UI are about to learn, the expensive way,
that **a UI without an authored contract is not a UI — it's a pile of plausible
screens that happen to share a logo.** Generators will keep getting better at
producing a defensible screen in isolation. That changes less than people expect,
because the problem was never the screen. The problem is *coherence across
screens* and *traceability to purpose*, and neither is something a better
generator supplies. They come from a human authoring intent and a system enforcing
conformance to it.

The endgame I'm working toward is a way of working where I spend my attention on
the part that's mine — authoring the journeys and curating the canon, the authorial
decisions about what my application is and how it should feel — and let the loop
derive, build, verify, and report coverage against what I authored. Faithfulness,
I can delegate. Intent, I cannot, and shouldn't want to.

That's the line I keep drawing: **let the agent be faithful, never let it be the
author.** The spec is mine, the canon is mine; conformance to them is the machine's
job. Once that boundary is clean, deterministic UI stops being an oxymoron and
becomes the only kind worth building.
