# Missions, Not Chats: Orchestrating Agent Work as Governed Units

*An essay from a personal engineering lab: the thinking, not the tooling.*

The default way to work with an agent is to open a chat and start talking. You
describe a task, it does some, you correct it, it does more, you correct again.
For a twenty-minute job this is fine. For anything real it is a trap, subtle
enough that you don't see it close.

In my lab I worked this way for a long time before I understood why it kept
failing. The agent didn't get dumber over a long session. *The session got
heavier*, and somewhere in that weight three things quietly broke at once. This
essay is about those failures, and the discipline I use instead: treating each
unit of agent work as a **mission**, a self-contained, governed package, rather
than a turn in an ever-growing conversation. Opinionated and provisional, like
everything from the lab; on this one the work told me I was wrong loudly.

---

## Why long ad-hoc chats drift

Three failure modes, and they compound.

**Context bloat.** A chat accumulates. Every dead end, every correction, every
half-read file stays in the window. By the time you're doing the part that
matters, the agent is reasoning over a transcript that is mostly noise (abandoned
ideas, reversed assumptions, superseded output) and it has no way to know which
earlier instruction you still mean. I've watched an agent faithfully honour a
constraint I'd retracted six exchanges earlier, because to it the retraction and
the original were just two more equally-present sentences.

**Lost provenance.** When the work lands, you can't reconstruct *why* it's the
way it is. Which decision came from a settled rule, which was improvised, which
rested on a file that has since changed? A long chat is one undifferentiated
blob, with no clean line from "this output" back to "this authority", and without
that line you can neither trust the output nor safely build on it.

**The orchestrator becomes the doer.** This is the one that cost me the most. I
would start a session intending to *supervise* (to plan, to check, to decide)
and end it having written the code myself, the agent reduced to autocomplete and
my own context so polluted with implementation detail that I'd lost the altitude
to judge the result. The supervisor had been absorbed into the work. And once
the only mind that was supposed to be checking the work is *inside* the work,
there is no check left. Nobody is watching, because the watcher is busy doing.

These aren't bugs you fix with a better prompt. They're structural properties of
treating an unbounded conversation as the container for work. The fix changes the
container.

---

## The mission as the unit of work

So I stopped thinking in chats and started thinking in **missions**.

A mission is a single, bounded unit of work with a clear goal, a defined
boundary, and a defined end. It has a beginning: it is *spawned*, deliberately,
with everything it needs, and a definite end: it *returns* a result that gets
*verified*. It is not a relationship you maintain; it is a job you dispatch.

The shift sounds small and is not. A chat is open-ended and stateful: its state
is the whole transcript, and that only grows. A mission is closed and
*re-grounded*: it begins from a clean context built for exactly this job, and
when it's done, it's done. Bloat can't accumulate across missions because there
is no "across."

The unit also gives you what the chat never had: a **seam**, a boundary where you
can attach governance. You decide what goes in before it runs and inspect what
comes out after. The conversation was all middle; the mission has a front door and
a back door, and that is where the control lives.

---

## The complete context bundle

A mission is only as good as what you hand it on the way in. The biggest lesson
from the lab: **an under-briefed mission doesn't fail loudly, it fails
plausibly.** It produces something that looks right on the wrong foundation, and
you don't find out until it's downstream.

So a mission must carry a *complete* context bundle when it is spawned: not a
one-line task, but everything the executor needs to do the job correctly without
asking and without guessing. I think of the bundle in layers, abstractly:

- **A charter**: who this executor is and how it behaves: the persona, the
  standing rules of conduct, the non-negotiables. The "how you work" layer, the
  same across many missions of the same kind.
- **The scope boundary**: what this mission may touch, and just as importantly
  what it may *not*. An executor told to "fix the export formatter" with no
  boundary will refactor the data layer on its way past; the boundary is what
  makes "out of scope" a detectable event rather than a review-time surprise.
- **The relevant slice of governance**: the part of the system's settled truth
  that bears on *this* job. I call this body of truth *governance as code*: the
  map of what exists, the rules, and the sanctioned procedures, kept as typed
  records in git, each rule stating how it is enforced (see
  [Honest Labels](18-honest-labels.md)). Not the whole rulebook; the slice. Handing over all of
  it is its own kind of bloat; handing over none is how you get work that
  violates a rule nobody told it about.
- **The goal and its spec**: the concrete objective and a precise definition of
  done: what "correct" means for *this* mission, sharp enough that the result can
  be checked against it rather than vibed.

I describe the *layers*, not a private schema, because the schema is system-
specific and the layers are the principle: a mission carries who-you-are,
where-your-edges-are, what-truth-binds-you, and what-done-looks-like. If any is
missing, the executor invents it, and an invented foundation is the most
expensive kind.

The enforcing discipline is unglamorous and I get it wrong constantly: **assemble
the full bundle every time, even when it feels redundant.** Spawning a mission
with "you know the drill, just do X" is how the foundation goes unstated. There is
no drill. There is only what's in the bundle.

---

## Passive orchestration

Here is the structural move that fixes the worst failure: the supervisor getting
absorbed into the work.

The orchestrator does not do the work. It **spawns the right persona to do the
work** and keeps its own context clean so it can supervise. When a mission needs
implementation, the orchestrator doesn't implement: it assembles the bundle,
spawns an executor with the right persona for *that* job, and steps back into its
role: planning, dispatching, checking, deciding. The heavy, detail-saturated
work happens *inside the executor's window*, where it belongs, and that context is
disposable. The orchestrator's window stays light, because the only thing it
accumulates is the shape of the work, not its substance.

I call this **passive orchestration**, and the adjective is the point: passive
about *doing*, active about *governing*. The orchestrator's value is entirely in
what a doer can't perform: holding the goal, knowing the governance, judging whether
the returned work meets the spec, deciding what happens next. The moment it
starts doing, it loses the altitude that made it useful, and you're back in the
long-chat failure with extra steps.

```
    ┌────────────────────────────────────────────┐
    │  ORCHESTRATOR: context stays clean           │
    │  plan · assemble bundle · spawn ·            │
    │  verify on return · gate · decide next       │
    └──────┬───────────────────────▲──────────────┘
           │ spawn (full bundle)    │ return (result)
           ▼                        │
    ┌──────────────────────────────┴──────────────┐
    │  EXECUTOR: context heavy + disposable         │
    │  does the work in its own window,             │
    │  discarded when the mission ends              │
    └───────────────────────────────────────────────┘
```

Spawning the *right* persona matters as much as spawning *a* persona. A reviewer
mindset and a builder mindset are different jobs; collapsing them into one session
that both writes and approves its own work reproduces, in miniature, the watcher
being inside the work. Different jobs get different executors with different
charters, and the orchestrator is the one thing that sees across them all.

This orchestration is what I now call the Factory: agent sessions that know
the rules and do the work. The sessions have roles. The orchestrator plans and
dispatches, a designer works out the journey and the shape, a builder writes
the change, a reviewer checks it independently, and an operator runs things on
the platform through the agent corridor. The session that builds a change does
not merge it. That is a rule I follow and review, and no mechanism enforces it.
There is one human operator, so "independent" here means a different session or
model, never a different accountable person. The Factory is one of the [four blocks](14-four-blocks.md) I use to
describe the lab.

---

## Verify on return, and the hard floor

A mission isn't done when the executor says it's done. It's done when the
orchestrator has **verified the returned result against the spec it sent in.**

This is the back-door seam, and it is non-negotiable. The whole point of a sharp
definition of done up front is that "done" becomes *checkable* on the way out.
Trust the goal; verify the artifact, not the executor's report of it: the
artifact itself. I've been burned often enough by a confident summary that didn't
match the actual output to make this a reflex.

And one floor beneath all of this I will not cross:

> **Never build on an unratified contract.**

If a mission's foundation (a contract, an interface, a decision the work depends
on) is still in *draft*, not yet *settled*, you do not build on it. You wait, or
you get it ratified first, but you do not let real work accrete on a foundation
that might still move.

I learned this the hard way. I let a run of missions build on contracts that were
merged-as-direction but not actually ratified. They *felt* settled because they
were written down and nobody was arguing. Then the foundation shifted, and
everything on top of it had to be reconsidered. The work wasn't wrong; it was
*premature*, which is the same cost with a kinder name. Now the rule is
explicit: before spawning, the orchestrator checks that every contract in the
bundle is ratified, not just present. That check is a written step, not a gate
in code. A draft in the governance slice is a stop, not
a go. You may build on what's settled, never on what's still in motion, and it's
the one place I refuse to let "it's probably fine" win.

---

## The human as escalation, not driver

The natural worry about all this autonomy is: where am I? The answer took me
longest to trust.

People build through the Factory by setting a goal and approving the plan. The
missions run inside that approval.

**The orchestrator resolves everything inside the goal and the governance.** A choice
between two valid implementations, a sequencing decision, a merge of work that
passes its gates, a correction sent back to an off-spec executor: all of that is
the orchestrator's job, and it should *make those calls*, not punt them. Handing
a human a running commentary of in-bounds decisions to approve is per-command
gating in a project-management costume: it grinds down the human's attention on
choices the system was built to make.

The human enters in exactly one situation: **escalation.** When something falls
*outside* the goal (a new objective, a change of direction) or *outside* the
governance (a rule that doesn't exist yet, a contract that needs ratifying, a
genuinely irreversible action with no settled precedent). Inside that boundary the
orchestrator resolves; at it, the orchestrator stops and asks.

The discipline this demands of me is to *not* be consulted on what the system can
decide. Staying in every loop is just the long-chat failure at a different
altitude. My attention is the scarce resource; I want to spend it on the handful
of decisions that genuinely need a human, the new goals and the new rules.
Everything else should resolve without me, and if it can't, the gap is in the
governance, not in the autonomy.

---

## One mission, as recorded

This is one record from the project ledger, not a benchmark. One run proves
nothing about the next one.

The mission was the first working slice of the control room, the decision
inbox. Times are relative to the moment I accepted the design, T+0. At T+58
minutes the first end-to-end walk ran in a test setup. One test decision was
opened, shown, revised, decided, and a second answer to it was refused. It was
then applied, with identical bytes at every layer, and it showed on a
phone-sized screen 27 seconds after it was opened. That walk found eight flaws
and four findings. At T+1 h 56 min a second walk ran on the fixed code.

Overnight, independent review sessions read each piece. The four builds needed
ten fix passes between them (two, three, two, three). The reviewers found two
serious defects in the record layer and eleven points in the screens. At
T+12 h 39 min everything was merged. A third walk on the merged code passed 27
screen checks and failed 3. A follow-up fixed those and merged at T+13 h 47 min.
At T+16 h 49 min the slice was live and reading real questions.

I intervened four times. I accepted the design at T+0, said "proceed to
completion" at T+9 h 50 min, and said to go faster at T+16 h 15 min. I also
answered one open question 8 h 45 min after it was asked.

Three things were left open. The history could still be rewritten by one
database role. The work record cannot tell which session wrote an entry. No
physical phone was used in the checks. The ledger records no model cost and no
operator minutes, so I cannot say what this mission cost, and there is no
simpler baseline to compare it with. The full record is on
[the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html).

---

## A design: how I would measure it

This section is a design only. I have not run it, and there are no results.

The question is whether orchestration with missions, a context bundle,
verification on return and an independent review session produces better
accepted changes than one capable agent in a sandbox with continuous
integration and a human review, and at what cost.

There are two arms. The baseline is one agent, one sandbox, the repository's
own tests, and a human who reviews the diff. The Factory arm is an
orchestrator, bounded missions, verification on return and an independent
review session, followed by the same human gate. Both arms would get the same model,
the same tools, the same repository state and the same time budget.

The task set is fixed in advance and drawn from real past work, in three kinds:
a contained bug fix, a change that spans several services, and an operational
change with a liveness requirement. Each task has a written definition of done.
I would include tasks I expect to be hard, and I would keep the ones that stall
or fail in the results.

Per task, I would record:

- accepted or not;
- scope violations, meaning anything touched outside the task's stated scope;
- rework rounds before acceptance;
- defects found after acceptance, within a set window;
- operator minutes, wall time and model cost;
- for the Factory arm, the share of cost spent on orchestration and review
  rather than building.

Several things would guard against fooling myself. The person judging
acceptance would
not know which arm produced the change. Each task would run more than once per arm,
because runs vary. The task list and the measures would be written down before any
run. Results are reported with the failures.

Two outcomes would change my mind. If the baseline matches the Factory on
acceptance and defects for contained tasks, the orchestration is overhead there
and should be reserved for the wide and the operational tasks. If the review
session rarely finds what the human gate would not, it is not earning its cost.

A second, separate check is for the controls rather than the agents. I would
build a set of inert fixtures: requests that must be refused and requests that
must pass. They run against the gateway and the hooks, and the report counts
false allows and false denials. That is a small adversarial test of the
controls. Fixtures now exist for two hooks and none for the gateway.

Status again: design only, not run.

---

## What I'm learning in the lab

Honest things, first-person, from doing this rather than describing it:

- **The bundle is harder to write than the work is to do.** When a mission goes
  sideways, the cause is almost always something I left out of the brief, not
  something the executor got wrong. Briefing well is the actual skill.
- **I keep wanting to skip the verify step, and it keeps catching things.** A
  result that *reads* complete and one that *is* complete are different events
  more often than my optimism predicts.
- **Premature is the sneakiest kind of wrong.** Building on a not-quite-ratified
  contract never feels like a mistake in the moment; it feels like momentum. The
  cost shows up later, all at once, larger than the wait would have been.
- **Staying out of the work is a discipline I have to renew constantly.** The
  pull to just-do-this-one-bit-myself is strongest exactly when I'm busy, and a
  polluted orchestrator can't supervise the next ten missions either.
- **Component-proven is not mission-proven.** I can verify every piece in
  isolation and still not have proved the loop runs end-to-end on a real job.
  Only running it for real closes that gap, and it's wider than it looks. I
have one published mission record, with timings and rework but no cost,
and no comparison against a simpler baseline: one sandboxed agent with CI and a
human review. Such a comparison would report task success, scope violations,
rework, operator minutes, wall time and model cost per accepted change,
including the tasks that stalled or failed. Until I have it, the loop is
plausible and unmeasured.
- **Delegating is the context-preserving move, not the expensive one.** I used to
  resist spawning a fresh executor because it felt like overhead. It's the
  reverse: a sub-agent runs in its own isolated window and only its *result* comes
  back, so the orchestrator's context stays clean. The bloat I was afraid of comes
  from the orchestrator doing the work *itself*, which also destroys its
  ability to supervise. Spawning the mission is how the supervisor stays a
  supervisor.
- **Which model runs a mission is a judgement to make and record, not a default
  to inherit.** Left alone, every executor silently ran on the same (most
  expensive) model the orchestrator did. Choosing per mission (by novelty, blast
  radius, trust-sensitivity, the cost of a wrong answer) and writing down the
  one-line why is what lets a mis-sized pick surface later instead of hiding in
  the bill.

There is a curated public snapshot of some of the code, which shows the contracts and not a deployment. The design is currently
ahead of the proof, which is an honest place to be but not a finished one.

---

## Where this goes

The industry's instinct, for now, is conversational: longer chats, bigger
windows, models more patient with a sprawling transcript. That solves the wrong
problem. A bigger window full of noise is still full of noise, and a longer
conversation still has no seams to govern at.

The unit that scales isn't the conversation. It's the **governed mission**: a
bounded job, spawned with a complete context bundle, executed by the right
persona in a disposable window, verified on return against a sharp spec, never
built on a foundation still in motion, with a supervisor whose whole discipline
is to plan, dispatch, check, and decide *without ever being pulled into the
doing.*

The endgame I'm working toward: I set goals and ratify rules, and a clean
orchestrator runs a stream of missions inside those bounds, resolving everything
in-goal and in-governance on its own, surfacing only the genuinely new. Not because
the agent does everything, but because the *structure* does the governing, so the
human doesn't have to do it by hand, one turn at a time, until they're too tired
to do it at all.

That's the lab's bet, and I have not yet measured it against a simpler setup.
What I do today is write a bounded brief, spawn a fresh session, and verify what
comes back.
