# The Council: Multiple Models as a Reliability Pattern

*An essay from a personal engineering lab: the thinking, not the tooling.*

I run a small lab. It is not a product or anyone's roadmap. It is where I
test claims with my hands instead of my opinions, and one of the claims I
kept tripping over was this: that a sufficiently good model is a sufficient
judge of its own work. I believed it for a while. Then I watched the same
model approve the same class of mistake, confidently, three times running,
and I stopped believing it.

This is how I've come to think about using *several* models, deliberately,
as a reliability mechanism. Not as an accuracy hack and not as a way to vote
my way to a right answer. As a way to catch the failure modes a single
intelligence cannot see in itself.

---

## The single-model blind spot

A model is a correlated system. Give it the same kind of problem and it
tends to reach for the same kind of answer, including the same kind of
*wrong* answer. That correlation is the whole point when you want
consistency. It is the whole problem when you want a check.

Two failure shapes follow from it, and they're the ones that bit me.

The first is **the repeated blind spot**. When a model misses something (a
boundary condition it doesn't weight, an assumption it treats as obvious, an
architectural option it never enumerates) it doesn't miss it *once*. It
misses it the same way every time, because the miss is a property of the
model, not of the moment. Asking it again is asking the same witness the same
question and being reassured by the same answer. You feel checked. You aren't.

The second is **grading its own homework too kindly**. Ask a model to
produce a design and then ask the *same* model to critique it, and you get a
critique shaped by the priors that produced the work. It finds the small
things and misses the structural one, because the structural one lives in an
assumption it never thought to question, the same assumption on both
passes. Self-review compounds confidence without compounding coverage. It is
the most expensive kind of reassurance: the kind that feels like diligence.

The naive fix is redundancy: run the model twice, or three times, average it
out. But redundancy of a *correlated* component buys you almost nothing.
Three copies of one model fail together. You don't get a second opinion; you
get the first opinion louder. Real redundancy requires **independence**, and
independence is the thing a single model cannot manufacture about itself.

---

## An independent panel, and why "independent" is the load-bearing word

So the move is not "ask the same model more." It is "ask *different* models,
trained by different teams on different data with different inductive
biases." When several genuinely distinct frontier models (different
architectures from different providers) reach the same conclusion, that
agreement carries information that one model's confidence never could. And
when they *disagree*, the disagreement is the gift: it points straight at the
soft spot in the reasoning, the place where the answer was a judgement call
wearing the costume of a fact.

Two design choices make this real rather than theatrical.

**Each member must be able to research, not answer cold.** A panel of models
all reciting from training is just three blind spots in a trench coat. The
value appears when each member can go *look*: pull current sources, reason
over fresh material, ground its claims, and arrive at its position by its
own path. I learned this the hard way: in an early version I had effectively
told two of the three members to answer from memory and skip the legwork, to
keep things fast. The result was fluent and shallow and agreed too easily.
Independence of *origin* without independence of *process* is a weaker thing
than it looks. The members have to do the work, separately, before their
agreement means anything.

**Each member must be independently attributable and bounded.** This is the
governance half, and it's not decoration. Every member runs under its own
scoped identity, reaches only the tools its role needs, and leaves its own
audit trail. So I can answer "which member said what, on what basis, at what
cost" after the fact, and I can trust the panel is independent at the wiring
level, not three calls quietly sharing one back end. A council you can't audit
per-member is a council whose independence you're taking on faith, which is
exactly the thing the council was supposed to remove. The scoping and the
audit come from the [trust plane](03-the-trust-plane.md), which I now call the
agent corridor.

```
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ member A │   │ member B │   │ member C │
        │ model α  │   │ model β  │   │ model γ  │   each: own identity,
        │ researches│  │researches│   │researches│   own tools, own audit
        └────┬─────┘   └────┬─────┘   └────┬─────┘
             └──────────────┼──────────────┘
                            ▼
                    ┌───────────────┐
                    │  synthesiser  │  weighs, does not tally
                    └───────────────┘
```

---

## Synthesis is weighing, not voting

Here is where most "ensemble" intuitions go wrong, and where I had to correct
my own.

The tempting model is majority vote: three members, two agree, the answer is
what the two said. It is tidy and it is wrong. Majority-vote-as-truth assumes
the members are independent *and equally reliable on this question*, and on
any interesting question they are not. Two members can share a bias the third
correctly rejects; the third, outvoted, was right. On a hard call the lone
dissent is frequently the signal, not the noise, precisely because a model
willing to disagree with two peers is a model that found something the
correlation missed.

So the synthesiser's job is not to count. It is to **weigh**. To read the
three positions and ask: where do they actually agree, and is that agreement
load-bearing or just shared prior? Where do they diverge, and *why*? Is it a
genuine fork, or did one member simply have better sources? Which claims are
grounded in something checkable and which are assertion? A good synthesis
surfaces the disagreement explicitly rather than dissolving it, because the
disagreement is the most useful thing the council produced. The output I want
is not "the answer is X." It is "two members converge on X for these reasons;
one argues Y on this basis; here is which is better-grounded and here is the
real fork you, the human, are actually deciding."

Consensus is not the goal. **Honest disagreement, made legible, is the
goal.** A council that always agrees has told me nothing a single model
wouldn't have, and has charged me three times over for the privilege.

---

## Where a council earns its cost, and where it's pure waste

A council is expensive. Several research-grade model runs plus a synthesis
pass cost real money, real latency, and real attention to read. So the
governing question is never "could I convene one?" It is "does *this* decision
deserve one?" My rule of thumb has three triggers.

**High stakes.** The cost of being wrong is large or slow to reverse: a
structural choice, a security boundary, a decision other work will be built
on top of. When a mistake is cheap to undo, a single model's first answer is
fine; you'll find out fast and fix it. When a mistake compounds, the price of
a second independent eye is trivial against the price of the error.

**Genuine ambiguity.** There's no lookup-able right answer, the trade-offs
are real, and reasonable experts would differ. This is exactly where one
model's confidence is least trustworthy and most seductive: it will give you
a crisp answer to a question that doesn't have one. A council turns that false
crispness back into the honest fork it always was.

**Design forks.** Two or three viable paths, and the choice shapes everything
downstream. Here I specifically *want* the disagreement. Sending the fork to
independent models and reading where they split is often how I discover that
what I framed as "A versus B" was really hiding an unexamined C.

And the inverse, stated as plainly: a council on a **routine, cheap-to-reverse
call is pure waste**: latency and cost and reading time spent to triple-check
something a single model resolves correctly and a quick test would catch
anyway. Convening the panel to settle trivia, or to decide something I'll know
the truth of in five minutes, isn't rigor. It's ceremony. The discipline is
not "always convene the council." It is "convene it only when the decision is
worth the panel."

---

## Bounding cost and latency

Once I accepted the council is for the few expensive decisions, the
engineering became about making *those* runs tolerable rather than making all
runs cheap.

- **Fan out, don't queue.** Independent members on independent back ends run
  concurrently. Total latency should be the *slowest* member, not the *sum*.
  Serialising independent vendors is the single easiest way to make a council
  feel unusable, and I made exactly that mistake first.
- **Make it asynchronous.** A grounded research pass takes minutes. So the
  call returns a handle immediately and I collect the result when it's ready,
  instead of holding everything hostage to the slowest thinker. The council
  runs in the background; I keep working.
- **Bound every member.** Hard per-member and overall time limits, so one
  member that wanders can't hang the whole panel.
- **Gate on worth, not habit.** The cheapest council run is the one you
  correctly decided not to convene. The triggers above are themselves the
  primary cost control.

The point of all this is to keep the council a *deliberate, affordable
instrument for hard calls*, not an ambient tax on every decision.

---

## What I'm learning in the lab

A few honest things, first person, from running this rather than admiring it:

- **The disagreement is the product.** I started chasing consensus,
  treating a unanimous panel as success. Backwards. The runs that changed my
  decision were the ones where a member broke ranks and turned out to be
  right. A council that always agrees is a council you don't need.
- **Self-review is a comfortable lie.** Watching one model critique its own
  design and miss the same structural flaw twice cured me of "just ask it to
  check its work." It checks the work; it can't check its own blind spot.
  Nothing made of the same parts can.
- **Independence is fragile and easy to fake.** It's tempting to take the
  cheap path, letting members answer from memory or quietly share a back end,
  and still call it a council. That gets you the *aesthetics* of a second
  opinion with none of the substance. The independence has to be real at the
  wiring level or the whole exercise is theatre.
- **Most of the engineering is restraint.** The hard part wasn't wiring three
  models together. It was building the judgement about *when not to*, because
  a council I reach for reflexively stops being a reliability tool and becomes
  an expensive habit.
- **Synthesis is the skill.** Anyone can fan out to N models. Turning N
  partly-conflicting expert opinions into a weighed, honest, decision-grade
  answer: that's the part that's actually hard, and the part I'm still
  getting better at.
- **Where a deterministic gate exists, the council stops voting and starts
  selecting.** Weighing opinions is the right move when the answer is a matter of
  judgement. But when there's an *objective* check (the kind the [deterministic
  UI](06-deterministic-ui.md) loop runs) the sharper pattern is to sample several
  candidates and keep the one the gate scores highest: a verifiable reward, not a
  show of hands. Same fan-out, but the judge is a measurement instead of a vote.
- **Be honest about a member that's down.** A model on one provider once failed to
  *authenticate* and I nearly recorded it as "that engine is gone." Silent absence
  and a confident death-verdict are both lies; the honest thing is to surface a
  member as erroring, *with its cause*, and never let a panel quietly shrink
  without saying so. A council that hides its own gaps isn't a reliability tool.

I'm building a reference implementation of these ideas as I go. It's
in-progress and not something I'm pointing anyone at yet.

---

## Where this goes

The industry reflex is to wait for one model good enough to trust alone. I
think that's the wrong thing to wait for. Even a perfect model is a *single*
perfect model: one set of biases, one blind spot, one way of being
confidently wrong. The reliability of a judgement doesn't come from the
quality of one mind; it comes from the *independence of several*, and from a
synthesis honest enough to surface where they part ways instead of papering
over it.

The council pattern isn't the answer to everything. It's an expensive
instrument and most decisions don't earn it. But for the handful that do, the
ones where being wrong is costly and the truth is genuinely contested, I'd
rather have three independent minds disagreeing in the open than one mind
agreeing with itself. The endgame isn't a model I trust blindly. It's a
small, deliberate panel I convene for the calls that matter, and the
judgement to know which calls those are.

In the [four blocks](14-four-blocks.md) I now use to describe the lab, the
council is a tool the reviewer role can reach for inside the Factory. It is one
instrument among several, not the place where decisions are made.

That's the lab's question, restated as a goal: not how to trust one model,
but how to stay honest using several. The only way to find out is to build it
and watch.
