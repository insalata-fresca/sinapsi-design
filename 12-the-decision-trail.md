# The Decision Trail: Observability for Systems That Act Without You

*An essay from a personal engineering lab: the thinking, not the tooling.*

The first time an agent did something in my infrastructure that I hadn't
watched it do, I had to answer a question I'd never needed to answer about my
own systems: **not "what happened," but "why did the system let it?"** I work
this kind of thing out in a personal lab, with my own hands.

I had the usual observability. Metrics said the services were healthy. Logs
said a request came in and returned. A trace said it took two hundred
milliseconds and touched four hops. All of it was true and none of it
answered the question I actually had, which was whether the action *should
have been allowed*, by what rule, on whose authority, and how I'd know if that
rule had quietly stopped applying. The standard stack watches the *system*.
When an agent is the one acting, the thing you most need to watch is the
stream of *decisions* the system made on its behalf.

---

## The blind spot in the usual three pillars

Metrics, logs, and traces are built to answer questions about a system that a
human is driving. Is it up? Is it fast? Where did the request go? Those are
the right questions when the interesting variable is *load* and the actor is a
person whose intent you can ask about later.

An autonomous actor moves the interesting variable. The intent is no longer in
a human's head to be recalled; it's distributed across the machinery that
decided, per action, what the agent was permitted to do. And that machinery is
exactly what the three pillars don't capture. A log line records that a command
ran. It does not record that *a policy was consulted, returned allow, and rested
that allow on this relationship and this rule*. A trace shows the hop from
gateway to host. It does not show that the gateway *asked a question* (is this
identity permitted this tool, is this command a read or a write, does this
action need a human) and got an answer.

So the load-bearing question for an autonomous system, *why was this allowed?*,
falls straight through the usual instrumentation. Not because anyone
neglected it, but because the decision was never modelled as a thing you
observe. It happened, invisibly, in the space between the log lines. When an
incident finally makes you ask the question, you're reconstructing the
answer from shell history and hope: the same failure the [trust
plane](03-the-trust-plane.md) essay starts from, wearing different clothes.

---

## Make the decision a first-class event

The move that fixed this for me is the same move I made for writes in the
[tool plane](10-the-tool-plane.md), pointed at a different noun. There, the
rule was *a tool that changes the world and tells no one is an unlogged
mutation.* Here it is: **a system that decides what an agent may do and records
only the outcome has hidden its most important behaviour.** Every place the
machinery decides something on the agent's behalf should emit that decision as
a typed event.

And there are more of those places than "authorization" suggests. Across the
substrate I keep coming back to the same shape:

- *may this identity call this tool?*: the access decision at the gateway
  (the agent corridor, in my current name for it)
- *is this command a read, a write, or a secret-read?*: the per-action
  effect decision
- *does this action need the operator?*: the human-in-the-loop decision, which
  lands as a card in the decision inbox of
  [the control room](19-the-control-room.md)
- *do the old and new implementations agree?*: the
  [equivalence](04-proving-equivalence.md)
  verdict
- *does this screen conform to its authored spec?*: the
  [deterministic-UI](06-deterministic-ui.md)
  verdict

Every one of those is a judgement the system makes, continuously, without me.
Every one of them belongs in a stream. So each emits a **decision event** with
a common envelope:

```
 decision {
   subject      : who / what is acting, in which session
   question     : which decision was this (access · effect · human · parity · conformance)
   verdict      : allow · deny · needs-human · equivalent · divergent · pass · fail
   reason       : the rule, relationship, or evidence it rested on
   enforced     : did this verdict actually bind, or was it only observed?
   correlation  : the id that threads this decision to the others in the same action
 }
```

The `enforced` field is the same honesty that [Honest Labels](18-honest-labels.md)
asks of every rule: a verdict says whether it bound or only watched.

I should say where this stands. The envelope is a design I am building
toward, and not every layer emits it today. Of the layers it lists, the
gateway's access decision is enforced by code. So is the check that classifies a
command as read, write or secret, since 18 December 2026; before that it
observed and did not block. Whether a person must be asked is enforced only for
a short list of commands, since 22 December 2026, and observed or judged for the
rest. The `enforced` field exists to say exactly that, per verdict.

The envelope is the whole trick. It is **one shape for every decision**, so a
single consumer can read the entire judging surface of the system without
knowing which layer produced any given verdict. Not five bespoke log formats in
four services that you join by hand at three in the morning: one stream of
decisions, queryable, in a shape that doesn't change when I add a new kind of
judge. The audit trail stops being an append-only pile you *read* and becomes a
decision stream you *query*: *why was this allowed* has an answer with a rule
attached to it, and *when did that grant start applying* has a timestamp.

---

## One action, one thread: the correlation id

A single agent action rarely passes through a single decision. It passes
through several, each answering a different question: the gateway asks whether
the identity may call the tool; a layer inside asks whether the specific
command is a read or a write; a floor asks whether the effect is one no session
may take unattended. Three questions, three verdicts, one action, and to
answer *why was this allowed* you have to see all three together.

That only works if they share a thread. So the discipline is to **stamp a
correlation id at the point the action enters and carry it, unchanged, through
every layer that decides anything.** Then the whole per-action decision chain
is one query keyed on one id, instead of a manual join across logs that don't
know about each other. The chain reads like a sentence: *this identity, in this
session, asked to run this command; access said allow on this relationship;
effect classified it a write; the human-floor said proceed because the target
was reversible.* One story, assembled by the id, not by me.

I'll be honest about where this is still weak in my own lab, because it's the
part I most want to pretend is finished. Getting every layer to *carry* the
same id turns out to be the hard engineering. Some of the layers I inherited
have no slot to thread an id through, so today they join on a content digest of
the request, computed independently in each layer, matching *by coincidence of
input* rather than by a shared token. It mostly works and it is exactly the kind
of "mostly" that betrays you on the one request where two actions hash the same.
The honest consequence is that two identical requests can be conflated, so
the trail cannot yet always tell two attempts apart. A per-attempt id, minted
when the request enters and carried through every layer, is the fix, and it is
the seam I'm still closing. The essay would be dishonest if it claimed
otherwise.

---

## Shadow before enforce, but put a clock on it

A new decision layer should never arrive already holding the power to stop
things. It should arrive **observing only**: it computes its verdict and emits
it onto the stream, but the action still runs. That way I get to measure the new
judge against reality (how often would it have said no, and would it have been
*right*) before it can turn a bug into an outage. Shadow-first is how you earn
the right to enforce.

But shadow has a failure mode of its own, and it's seductive precisely because
it feels safe: **shadow forever.** A judge that only ever watches, with no date
on which it must either act or be removed, is a permanent source of "we'll get
to it" that quietly teaches everyone the decision doesn't matter. It's the
comfortable corner where you can say the layer exists without ever standing
behind it.

So every shadow layer gets a **bake-window clock**: a date at which it must
end in one of three ways. *Enforce*, because the observed decisions show it's
safe. *Narrow*, because they show it's wrong. Or *re-ratify*: a person decides,
on the record, to keep watching for a stated reason and a new date. What is
not allowed is the date passing with nothing decided, which has happened to
one of my own layers. A calendar review and a promotion criterion serve
different purposes: the date forces a decision to be made, the criterion says
what evidence would justify it. A date without a criterion is a deadline for
guessing, and a criterion without a date can wait forever. This
is the keystone from the [manifesto](00-agentic-delivery-manifesto.md)
(*maturity is a measurement, not a milestone*) made operational for the one
place it's easiest to let slide. The evidence sets the pace; the clock just
stops the evidence from being ignored forever. And the decision stream is what
makes the measurement possible: you can only "enforce with data" if the shadow
layer was emitting data the whole time. What that earned authority could *become* (a
per-class trust that has to keep being earned and can be revoked as fast as it
was granted) is a design, not something running, and it is its own subject:
[Continuous Trust](13-continuous-trust.md).

---

## Don't answer the same question in two places

Here is the lesson that cost me the most and taught me the most, and it's the
one I'd carry to any system with more than one layer of guard.

Defence in depth is a real and good instinct, and it has a treacherous cousin:
putting the *same* check in several layers, on the theory that redundancy is
safety. It isn't. Two layers answering the *same* question don't reinforce each
other, they **drift**, and the cheaper, earlier layer answers the question
*worse* because it has less context to answer it with.

The lab finding that drove this home: I ran a coarse catastrophe-blocker in
front of everything, in shadow, for a stretch: a simple pattern-matcher meant to
stop the handful of genuinely unrecoverable actions. In that stretch, *every single
one of its alarms was a false positive.* Not most. All of them. It flagged
innocent actions because its patterns matched a substring inside an unrelated
name. At one point it "protected" me from cloning a perfectly ordinary
repository because the repo's name contained a fragment of a dangerous path.
Meanwhile a richer classifier one layer down, the one that actually understood
the structure of a command, was answering the same question correctly the whole
time.

The wrong fix is to tune the blocker's patterns until the false positives stop.
That's a lifetime of whack-a-mole maintaining a second, worse copy of a
judgement you already make well elsewhere. The right fix is to stop having two
judges of the same thing: **compile the shallow layer's fast-path from the deep
layer's model**, so there is one authored source of truth for "what is this
command," and every layer that needs the answer derives it from that one place
instead of re-deriving it badly. One question, one answer, many consumers. A
decision stream is what let me *see* the drift (the shallow judge and the deep
judge disagreeing, in the same shape, side by side), which is the only reason I
caught it before it enforced.

---

## Alarm on the silence, not just the spike

Most monitoring watches for the wrong thing to *appear*: a spike of denials, a
burst of errors. Worth watching. But a decision stream lets you watch for
something a pile of logs never could: the wrong thing *disappearing*.

When the count of authorization decisions drops toward **zero**, the naive read
is "great, nothing's being blocked." The true read is far worse: **something
stopped asking.** A layer that should be consulted on every action has fallen
out of the path, or a runtime quietly reverted to trusting by default, and the
absence of denials isn't safety. It's the guard having left its post. I once
had a perfectly good policy engine deployed *beside* the live path instead of
*in* it, answering no questions at all, and it looked done because nothing was
failing. The number that would have told me was the decision count, and it was
zero, and I wasn't watching it.

So the alarm I would put first is the one on silence: *alert when the
decisions stop.* A judge that isn't being asked anything is not a judge that's
been vindicated. It's an orphan, and the emptiness where its verdicts used to
be is the clearest signal you'll get that something is now trusting where it
should be checking. Noise tells you a rule is firing. Silence tells you a rule
has stopped mattering, and that's the one that ends in an incident.

---

## What I'm learning in the lab

A few honest things, first-person, from building this rather than admiring it
on a slide:

- **The decision stream is dead weight until the one day it isn't.** Most days,
  emitting a typed verdict for every allow and deny is overhead I pay and never
  read. The bet is that the day I need to answer *why was this allowed, by what
  rule, on whose authority* with a single query instead of a forensic
  reconstruction, it pays for every quiet day at once. Same economics as an
  [audit trail](03-the-trust-plane.md); sharper payoff, because a decision
  carries its *reason*, not just its fact. I have not yet had that day with the
  full chain in place.
- **The correlation id is the hard part, and joining on a digest is a
  time bomb.** Threading one real id through every layer is unglamorous plumbing
  that nobody budgets for, so it's the first thing skipped, and the coincidence-
  based join you reach for instead works right up until two identical requests
  are taken for one attempt.
- **Shadow-forever is its own outage, delayed.** A judge with no clock isn't
  cautious; it's abandoned. The date to enforce, narrow or re-ratify with a
  reason is what turns "we have that layer" from a comforting sentence into a
  true one.
- **Two classifiers of the same thing will always drift, and the cheap one
  loses.** I no longer defend in depth by *duplicating* a judgement; I defend in
  depth by making distinct layers answer *distinct* questions, and compiling any
  shared answer from a single authored source.
- **The alarm I'd keep if I could keep only one is the zero-alarm.** Every other
  signal tells me a guard is working. That one tells me a guard has silently
  stopped, which is the failure that actually hurts.

I'm building a reference implementation of these ideas as I go: a common
decision envelope, a read-only surface that renders the live chain, a demo mode
that shows the shape without any live system behind it. It is unfinished, and
the thinking is ahead of the code. There is a curated public snapshot of some
of the code, which shows the contracts and not a deployment. I also have no
adversarial test of the gateway itself. The audit stream does hold real denials
of an identity with no grant for a tool, but "the gate says no" has not been
attacked ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)).

---

## Where this goes

I think teams operating autonomous systems are about to learn, the expensive
way, that **the observability that matters for an agent isn't CPU and latency.
It's the decision trail.** The dashboards will keep getting better at telling
you the service was healthy while the agent did something it should never have
been allowed to do, because "healthy" and "authorized" are different questions
and only one of them is on the wall. What separates a fleet you can let run
unattended from one you have to babysit is whether every judgement it makes on
its own behalf is a legible, queryable, correlated event, and whether you're
alarmed the moment those judgements go quiet.

What I'm working toward is one query that answers *why was this allowed*
across every layer (access, effect, human floor, parity, conformance), joined
by one per-attempt id, resting on named rules and relationships, with a date on
every layer that still only watches and an alarm on any layer that stops being
asked. Today part of that runs and part is design, and the labels in [Honest
Labels](18-honest-labels.md) say which. The first piece I would finish is the
per-attempt id, because every other join depends on it.
