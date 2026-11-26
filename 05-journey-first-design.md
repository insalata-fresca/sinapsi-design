# Journey-First: Designing the User Before the Screen

*An essay from a personal engineering lab: the thinking, not the tooling.*

I keep asking agents to build interfaces, in my personal lab, and I keep
getting the same disappointment back. The screen renders. The spacing is right, the colors
are on-system, the components are the good ones. And it is not usable. The
button I need is one click too deep; the thing I came to decide can't be
decided without leaving the page; the empty state tells me nothing about what
to do next. It *looks* like a designer touched it and *behaves* like nobody
ever asked who would use it.

That gap, between a screen that looks fine and a screen that *works*, is the
subject of this essay. I've come to believe it has a single, structural cause,
and that the cause is not a craft problem. It's a sequencing problem. I keep
building the screen before I've designed the user.

---

## Render-first is the default failure

Hand an agent (or, honestly, most engineers under deadline) the instruction
"build a screen for X," and the very first artifact produced is markup. A
layout. Components arranged on a grid. The work begins at the pixel.

This feels like progress because there's something to look at. But look at
what was skipped to get there. Nobody wrote down *who* this is for. Nobody
named the *job* they're trying to finish. Nobody mapped the *path* they take
through that job, or marked the points where they have to stop and decide
something, or asked what information a person needs *in hand* to make each of
those decisions well. The render starts from the data the system happens to
have and arranges it attractively. The user is inferred backwards from the
layout, if they're considered at all.

I call this **render-first**, and it is the default failure mode of UI work in
the agent era specifically because rendering is the part agents are *good* at.
A model trained on a billion well-styled components will give you a beautiful,
plausible, on-brand screen on the first try. The fluency is the trap. It
produces an artifact confident enough to look finished, which suppresses the
question that should have come first: *finished at what?*

The tell is always the same. Someone reviews the screen, says it "doesn't
match the vision" or "feels off," and can't say why. The why is that the screen
was never derived from anything. It's an artifact, not a conclusion. There is nothing
behind it to match *to*.

---

## Design the user first

The half of design that decides usability happens before any pixel exists. It
is comprehension, and it has a definite shape. Before I let anything render, I
make four things explicit.

**Who is the user.** Not "a user" but a specific person with a role, a level of
expertise, a context they're working in, and a frequency. The person who
touches a screen once a quarter under stress needs a different design than the
expert who lives in it eight hours a day. A persona isn't decoration; it's the
variable every later decision is a function of.

**What job they came to do.** Stated as the outcome they want, not the feature
they'll use. "Approve or reject this piece of work" is a job. "View the
approvals table" is a feature. The job is the thing the screen exists to
complete, and naming it honestly is harder than it sounds, because it forces you to
admit what the screen is *for*.

**The journey through that job.** The stages, in order, from the user arriving
with an intent to leaving with the job done. Each stage has steps, and some
steps are **decision points**: moments where the user must choose, and the
quality of the whole experience hinges on whether they can choose well.

**The information each decision needs.** This is the one that, when I started
doing it deliberately, changed my output the most. At every decision point I
write down: *what does this person need to see, right here, to decide without
going to find it?* If the answer is "the cost, the recent history, and the
predicted effect," then those three things must be on the screen, at that
moment, co-located. A decision point starved of its information is the precise
anatomy of a UI that "looks fine but isn't usable."

Take a neutral, invented example: a screen where someone reviews a proposed
change before it goes live. Render-first gives you a tidy diff and a green
"Approve" button. Journey-first asks: at the moment of approving, what does
this person need to decide *yes*? Probably the diff, yes, but also how risky
this change is, what it touches, what happens if it's wrong, and how to undo
it. If approving requires clicking away to three other places to assemble that
context, the screen has failed the journey even though it renders perfectly.
The button was never the hard part. The *decision* was.

---

## Derive the UI from the journey, not the reverse

Once the journey exists, the UI stops being invented and starts being
*derived*. Each decision point maps to a surface. The information that decision
needs becomes what must be co-located on that surface. The user's required
choice becomes the primary action. The places they can get stuck become the
empty, error, loading, and stale states you must design rather than discover in
production.

```
who + job  →  journey (stages → steps → decision points)
                                   │
                   each decision point needs: information
                                   │
                                   ▼
        a surface that co-locates that information,
        offers the one action the decision requires,
        and handles every state the path can be in
```

This inverts the dependency that render-first gets backwards. In render-first,
the screen is the source of truth and the user is reverse-engineered from it.
In journey-first, the journey is the source of truth and the screen is a
*consequence* of it. That single reordering buys you something concrete: a test
for whether a screen should exist at all. **A surface that can't be traced back
to a decision point in someone's journey is a finding, not a deliverable.** It
either earns its place by serving a real decision or it doesn't get built. This
is also, not coincidentally, the cure for "off-vision drift": a screen can't
drift from a vision it was derived from.

I want to be precise about what I'm *not* claiming. Journey-first doesn't
replace visual craft. The look-and-feel discipline (the spacing, the
typography, the component taste) is a separate and real skill, and it runs
*after* this. Journey-first owns the front half (who, job, journey, wiring);
craft owns the back half (does the derived screen look and feel good). Conflate
them and you get exactly the failure I started with: a system excellent at the
back half and blind to the front.

---

## The over-optimism problem

Here is the part that took me longest to take seriously, and it's specific to
designing *with a model*.

A model asked to walk a user through a UI it just produced will tell you the
user sails through. It "completes" tasks a real human would fumble. It finds
fewer dead-ends, fewer points of confusion, fewer missing-information moments
than an actual person would hit, because it is, in a quiet way, grading its
own homework, and it is an optimist about its own work. This isn't a flaw you
can prompt away with "be critical." It's a systematic bias: the same model that
designed the screen is the wrong instrument to judge whether the screen works,
for the same reason the author is the wrong proofreader.

If you let that optimism stand, journey-first quietly collapses back into
render-first with extra steps. You did the comprehension, you derived the UI,
and then a cheerful self-assessment waved it through, and the decision point
starved of its information shipped anyway.

So the critique has to be a **deliberate, separate step**, designed to correct
for the bias rather than inherit it. Two things make it work in my lab:

- **Make it adversarial on purpose.** The usability critique is framed not as
  "does this work?" but "find where this *fails*; assume the user gets stuck
  and locate exactly where." Prompting explicitly for failure recovers the
  failure points the optimistic default glosses over.
- **Ground it in something outside the model's own opinion.** A judgement
  anchored to a curated body of known usability failure modes (a corpus, a
  heuristic set, a checklist of the ways real users get stuck) is far more
  accurate than a model reasoning from its own taste. The accuracy comes from
  the grounding, not from the cleverness of the judge. The same screen, judged
  against "here are the forty ways approval screens fail," produces findings;
  judged against "use your judgement," produces applause.

And the critique judges the *journey*, not the craft. It asks one question:
*can this specific person complete their job on this specific screen?* Walk
them through, step by step, and name where they stall, which decision lacks its
information, where the path dead-ends with no obvious next move. That's a
different question from "is this beautiful," and it needs its own pass.

---

## Many eyes see more of the user

One more correction compounds with the bias fix: don't model the user with a
single perspective.

A single model, however good, has a characteristic blind spot: it tends to
imagine one kind of user and one happy path. Asked the same "map this journey"
question, different models surface genuinely different things: one finds an edge
persona, another a journey step the first skipped, a third a decision point
nobody named. The value isn't a vote; it's *coverage*. Three partial maps of
the user, synthesized, cover more of the real human than any one map alone.

The sharpest version of this assigns *perspectives*, not just different
sources: a novice-operator advocate who asks "would a first-timer survive
this?", a domain expert who asks "does this respect how the work actually
gets done?", an accessibility lens who asks "does this work for someone who
can't see it or can't use a mouse?" Multi-perspective review on the
comprehension step, and again on the adversarial critique, produces a stronger
result for the same structural reason code review does: the failures one
reviewer is blind to, another catches.

This costs more than a single pass, and I'm honest about when it's worth it.
Mapping the journey, where divergent perspectives surface edge users and
missing steps, is where it earns its keep; deriving the spec, where the shape
is more mechanical, needs it less.

---

## What I'm learning in the lab

Honest things, first person, from doing this rather than theorizing about it:

- **Naming the job is the hard part, and the part I most want to skip.**
  "Build a dashboard" is comfortable because it commits to nothing. Writing
  down the actual job, the outcome someone needs, repeatedly exposed that I
  didn't know it yet. Most of my "bad UI" was really "unexamined job."
- **"What information does this decision need?" is the highest-leverage
  question I've found.** It converts a vague sense that a screen is off into a
  concrete, fixable list: these three facts are missing from this moment. It
  turns taste into engineering.
- **A model will always tell you its UI is great.** The first time I let the
  same model design and grade, I shipped something I'd already have caught with
  thirty seconds of adversarial reading. The separate, failure-seeking critique
  isn't a nicety; it's load-bearing, and leaving it out quietly undoes
  everything upstream.
- **Multi-perspective is worth it where the user is ambiguous, not where the
  work is mechanical.** I wasted effort fanning out the parts that didn't need
  it. The discipline is knowing which step is genuinely a comprehension problem
  and which is just transcription.
- **The strongest guardrail is the traceability rule.** "Every screen traces to
  a decision point" sounds bureaucratic until you watch it delete a screen
  nobody could justify. It's the same discipline as dead-code elimination,
  pointed at UI.
- **One screen, one job, and my worst screen broke exactly that rule.** The page
  I was least happy with was trying to be an overview *and* a place to act *and* a
  place to build, all at once; naming the single job each surface exists for was
  what unstuck it. A journey maps to one screen archetype, not a fusion of three.
- **Confirmation without habituation means restating the risk, not asking "are
  you sure."** A bare confirm trains the reflex that dismisses it; a confirm that
  shows the *actual* stakes (the diff, the check results, what's about to
  change) makes the user read. And the friction should be proportional: a
  reversible action gets a tap, an irreversible one gets the full stop. Same
  attention-is-scarce logic the [trust plane](03-the-trust-plane.md) (what I
  now call the agent corridor) applies to approvals, pointed at the screen. The [control room](19-the-control-room.md)
  is a worked example of the whole method: one cockpit whose cards each trace
  to a decision someone has to make.

There is a curated public snapshot of some of the code, which shows the contracts and not a deployment. The thinking is ahead of
the tooling.

---

## Where this goes

I think a lot of teams are about to learn, the expensive way, that **fluent
rendering made the front half of design *more* skippable, not less**, and that
the skipped half was always the half that decided whether anyone could use the
thing. The screens will keep getting prettier on the first try. That changes
less than it appears to. What separates a UI someone can actually do their job
on from a confident, attractive artifact is the part the render hides: a named
user, an honest job, a mapped journey, the information each decision needs, and
a critique built to disbelieve the optimist who drew the screen.

The endgame I'm working toward isn't "the agent designs the UI." It's a method
where the user is modeled first and explicitly, the interface is *derived* from
that model rather than guessed, and the judgement of whether it works is
deliberately separated from the act of making it, so that the half of design
that decides usability stops being the half I skip. In practice that means I write down the user and
the journey before I ask an agent for a screen.
