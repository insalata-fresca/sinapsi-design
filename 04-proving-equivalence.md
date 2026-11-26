# Proving You Didn't Break It: Equivalence by Parallel Run

*An essay from a personal engineering lab: the thinking, not the tooling.*

In my lab I keep a short list of the changes that actually scare me. Writing
a new feature isn't on it. Fixing a bug isn't on it. The thing at the top is
**migration**: taking something that already works, that real traffic
already depends on, and replacing it with a different implementation that is
supposed to behave *exactly the same*. A rewrite from one language to
another. A refactor that consolidates three code paths into one. Swapping a
hand-rolled component for a library. The promise in every case is identical:
"nothing changes for anyone downstream." The terror is that you cannot
actually see whether that's true until something downstream breaks.

This got sharper once I started letting an agent do the rewrites. An agent
can port a module faster than I can read it, but speed on a migration is
worthless without proof, and the agent's proof is always the same two
sentences: *"the tests pass"* and *"it looks the same."* I want to take both
apart, because neither is what I mean by **the new thing behaves like the old
thing.**

---

## "Passes the tests" is not "behaves the same"

A test suite encodes the behaviour someone **thought to write down**. That is
a tiny, biased sample of the behaviour a system actually exhibits in
production. The bugs that survive migrations live precisely in the gap: the
field that was always empty in the fixtures but sometimes isn't in real
traffic; the ordering the old code happened to preserve that nobody specified;
the malformed input the legacy path silently tolerated for years. Green tests
prove the new implementation satisfies the *assertions you imagined*. They say
nothing about the assertions reality will run against it tomorrow.

"Looks the same" is worse, because it feels like evidence. But reading is a
model of behaviour, not behaviour. Two implementations can look identical and
diverge on a leap-year boundary, a Unicode normalisation, a rounding rule, a
default one inherits and the other doesn't. **The map is not the territory,
and a migration is the one time the difference bites.**

So I hold a stricter definition. Behavioural equivalence is not a property of
the code or the tests. It is a property you can only establish by **running
both implementations against the same real input and comparing what they
actually do.** Everything in this essay follows from taking that sentence
literally. The same distrust of a green signal runs through
[Field Lessons](20-field-lessons.md): a pipeline that exits zero proves only
that a job exited zero.

---

## Observe, don't operate

The first design decision, and the one I get wrong if I'm not disciplined,
is *who is allowed to do what*. There are two jobs here and they must never
be the same component.

One job is to **operate**: build the new implementation, deploy it, run it,
feed it input, own its lifecycle. The other job is to **observe**: watch both
implementations, capture what they emit, diff it, judge whether they match,
and decide whether a cutover is safe.

I keep these on two strictly separate planes.

```
        ┌─────────────────────────────────────────┐
        │  OPERATION plane                          │
        │  builds · deploys · runs · feeds input    │
        │  owns the lifecycle of the candidate      │
        └───────────────┬───────────────────────────┘
                        │  "run this corpus"  ▲ "here is the result"
                        ▼                     │
        ┌─────────────────────────────────────────┐
        │  OBSERVATION plane (the verifier)         │
        │  captures · diffs · scores · gates        │
        │  NEVER builds, deploys, or runs anything  │
        └───────────────────────────────────────────┘
```

The rule that holds the whole thing together: **the verifier observes; it
never operates.** When it needs the new implementation to process a batch of
input, it does not spin that implementation up itself. It *asks* the operation
plane to run it, and then it only watches the result come back.

Why be this rigid? Because a verifier that can also operate is a verifier you
can no longer trust. The moment the thing judging equivalence can also reach
in and *change* the thing it's judging (restart it, reconfigure it, "just
nudge it so the diff passes"), its verdict is worthless. An umpire who can
move the ball is not an umpire. Keeping the planes apart is what makes the
evidence mean something: the verifier has no power to make the answer come out
the way it wants, so "equivalent" is a finding, not a preference.

There's a second payoff. Because the verifier only ever talks to systems
through their *observable surfaces*, it doesn't care what they're made of. The
old implementation can be a script, a compiled binary, a decades-old batch job
nobody can read; the verifier never imports its types or links its code. That
opacity is exactly what lets the same verifier prove equivalence for a port I
wrote this week and a legacy artifact I'll never be allowed to touch.

---

## The black box and the intersection

So I model each implementation as a **black box** described by nothing but its
**observable surfaces**: a small, deliberately spare contract:

- **Input:** how real input enters the box, so I can capture a corpus and
  later present it. (An event stream. A request log. A queue.)
- **Output:** the observable effects to compare. (Files it writes. Messages
  it emits. Responses it returns.)
- **Code:** only as a pointer for rebuilding or understanding, **never** as
  part of the comparison.

Nothing about *how* either box works appears at this boundary. That's the
point. The verifier compares boxes by what they emit, not by what they are.

The subtlety I learned the hard way is that the two boxes are **not
symmetric**. The old implementation's surfaces are *discovered and fixed*: I
am stuck with whatever it happens to expose. The new one, because I'm building
it, I can make *observable by construction* (richer output, a dry-run mode).
It is tempting to compare on that richer surface. That's a trap.

**Equivalence is diffed only on the intersection of what both boxes expose**,
which in practice is the *old* box's surface, the one the downstream world
already depends on. The new box may expose more; it is *required* to match on
the agreed comparison surface and nowhere else. Diffing on anything the old box
never emitted measures a difference that, by definition, cannot have broken
anything. The intersection is where "did I break it for the people who already
rely on it" actually lives.

---

## Capture, replay, diff

With the surfaces declared, the mechanism is almost boring, which is how I
know it's right.

**Capture.** I record a corpus of *real* input off the old box's input
surface (not synthetic fixtures, the genuine article). This is the single most
important ingredient, because it's the part the test suite could never give me:
the weird, malformed, edge-of-the-distribution input that real traffic
actually carries. I capture it once, through a sanctioned read path, and
freeze it. Optionally I also snapshot the old box's output on that corpus, a
"golden" recording of exactly how the thing being retired behaved.

**Replay.** I present the same frozen corpus to both implementations through
their *real input surface* and collect each one's output. (In the offline form
I run this in a throwaway, hermetic environment so it's fully reproducible and
touches nothing real. In a live form, the new implementation runs shadowed
alongside the old one: same real environment, but its output is diverted so
the old box stays authoritative and the shadow's results are observed off to
the side.)

**Diff.** Here's where a naive comparison falls apart. A raw byte-for-byte
diff drowns in *volatile* differences that mean nothing: timestamps,
generated identifiers, key ordering in a serialisation. So the differ first
**canonicalises** both outputs into a stable form, then runs a **field-aware**
comparison that masks the fields known to be legitimately volatile,
including patterns *embedded inside* string fields, the case that always trips
up the first version anyone writes. The output is a structured diff and a
verdict: equivalent, or here is precisely where and how they diverged.

That verdict is the product. Not "looks fine" but a specific, attributable,
re-runnable finding about observable behaviour on real input.

---

## Evidence-gated cutover

Now the part that ties it back to the thing that scares me. A single clean
diff is not permission to switch over. One run proves the boxes agreed *once*,
on *that* corpus. Real traffic is a moving distribution; the input that breaks
the new implementation may simply not have arrived yet.

So the cutover is **gated on accumulated evidence, never on a date.** Each
comparison emits an audit record and stores its full diff. The switch from old
to new is *held* until enough consecutive clean comparisons on real input pile
up to satisfy a policy I set in advance, "run them in parallel until the
evidence is overwhelming," made literal and queryable.

```
  capture → replay → diff → [clean? +1 : reset & investigate]
                              │
                              ▼
              evidence ledger accumulates
                              │
           policy met (N consecutive clean on real input)?
                ──no──► keep both running, keep comparing
                ──yes─► authorise cutover (old kept warm, snapshot taken)
```

This is the same discipline I apply everywhere autonomy meets
irreversibility: **maturity is a measurement, not a milestone.** A migration
ships when the evidence says it has earned the cutover, not when the calendar
says it's due. And critically, the verifier doesn't *perform* the switch: it
hands its verdict back to the operation plane, which acts. The judge judges;
the operator operates; the cutover is reversible (the old implementation stays
warm, a snapshot is taken first) right up until the evidence makes flipping it
the obvious, boring choice.

---

## Honest limits

I'd be lying if I claimed parallel-run equivalence proves correctness. It
doesn't, and it's worth being exact about what it can and can't do.

- **It proves agreement, not correctness.** If the old implementation was
  wrong, a perfectly equivalent new one is wrong in precisely the same way.
  Equivalence preserves bugs as faithfully as features. That's usually what
  you *want* on a migration, "change nothing observable", but it is not a
  correctness proof and must never be sold as one.
- **It only covers the corpus it has seen.** Equivalence on captured traffic
  is a strong statement about the past and a probabilistic one about the
  future. The longer you run in parallel on live input, the smaller the
  unseen tail, but it never reaches zero.
- **Non-determinism is the real adversary.** Anything that legitimately varies
  run to run (clocks, random identifiers, ordering, concurrency) must be
  modelled into the normaliser as "expected to differ," and every mask you add
  is a small surface where a *real* divergence could hide. Mask the narrowest
  possible thing; treat a growing mask list as a smell.
- **Side effects escape the frame.** If a box does something the comparison
  surface can't observe (a write you didn't declare, a call you didn't
  capture), the diff is silent on it. The verifier is only ever as honest as
  the surfaces you declared, which puts real weight on declaring them
  completely.
- **The delivery mechanism can diverge even when the logic doesn't.** I hit
  this directly: two implementations with identical *transformation* logic can
  still behave differently because of how each *consumes* its input: one
  reading the full history of changes, the other seeing only the latest value
  for each key (a compacted view). A replay of a frozen corpus feeds both the
  same thing and hides that difference entirely; only a genuine *live* parallel
  run, against a source that actually carries history, surfaces it. Offline
  replay and live shadow-run answer related but *different* questions, and
  conflating them will burn you.

None of these are reasons not to do it. They're reasons to be precise about
the claim. "Equivalent on this corpus, on this surface, modulo these masks" is
a defensible sentence. "Equivalent" full stop is not.

---

## What I'm learning in the lab

A few honest things from building this rather than theorising about it:

- **The corpus is the whole game.** I spent my early effort on the differ:
  the clever canonicalisation, the masking. The differ turned out to be the
  easy part. Getting *real, representative* input out of a running system and
  frozen into something I can replay is where the truth lives, and it's the
  part I kept under-investing in.
- **The first diff is always all noise.** Every single time, my first
  comparison run is a wall of differences, and every single time they're
  volatile fields, not real divergence. The temptation is to widen the masks
  until it's green. The discipline is to mask the narrowest thing that's
  *truly* volatile and treat the rest as signal. Green-by-over-masking is just
  "looks the same" wearing a lab coat.
- **Reusing the verifier on a second target is the real test.** A verifier
  that only works on the migration it was written for is a migration script. I
  only believed I'd built a *capability* the day I pointed the same engine at a
  structurally different second target (a different shape of output, a
  different consumption pattern) and it just worked. That generality is the
  difference between a tool and a one-off.
- **Holding the cutover is uncomfortable, and that's the feature.** Every
  instinct says "the diff's been clean for a while, just flip it." Writing the
  evidence policy down *before* the runs start is what stops me from
  retroactively deciding that "a while" was enough. The gate exists to
  out-stubborn my own impatience.
- **The same shape guards more than migrations.** I built this to prove a rewrite
  was safe, and then found the identical discipline promoting a new *policy* layer
  from watching to enforcing (the [agent corridor](03-the-trust-plane.md) puts new layers through this, as a practice
and not a mechanism): run it in shadow, diff what it *would* have decided
  against what actually happened, and refuse to let it enforce until that diff is
  clean. "Old versus new on real input, gated on evidence" turns out to be the
  general move for any change where being wrong is expensive and reversibility is
  running out, which is also why the [decisions a system
  makes](12-the-decision-trail.md) belong on the same kind of stream the diffs do.

There is a curated public snapshot of some of the code, which shows the contracts and not a deployment. The value here is the shape
of the argument, not the code under it.

---

## Where this goes

I think "prove you didn't break it" becomes one of the load-bearing
capabilities of agent-driven engineering, precisely because agents make
migrations *cheap to attempt* and leave the *proving* exactly as hard as it
always was. An agent that rewrites a module in an afternoon hasn't moved the
risk; it's moved the bottleneck onto verification. The teams that trust agents
with their oldest, scariest code won't be the ones with the best
code-generation. They'll be the ones who can stand behind a sentence like
*"old and new ran side by side on real traffic, here is the diff, the evidence
ledger, and the policy the cutover had to clear."*

The endgame I'm working toward is a world where a migration stops being an act
of faith. Where "looks the same" is a thing I say casually and then go *prove*,
on real input, on the surface that matters, with the switch held until the
evidence (not the calendar, not the demo, not my own optimism) says it's
earned. That's a slower way to release a rewrite. It is the version I can defend
afterwards with a diff and a ledger.
