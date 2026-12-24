# Continuous Trust: Governing a Judge You Don't Watch

*An essay from a personal engineering lab: the thinking, not the tooling.*

Once I could see the decisions my system made on an agent's behalf, where the
layers emit them (the
[decision trail](12-the-decision-trail.md)) I assumed the hard part was done.
It wasn't. Seeing a judgement and standing behind it are different things, and
the gap between them is what people mean when they say *governance*. This
essay sets out how I would close that gap. It comes from a personal lab, and it
is a design, not a report on something running.

The decision trail answers *why was this allowed*. It does not answer the
questions that arrive the moment you let the system act on more than a toy:
**who is accountable for the judge? Who checks the verdicts, and is that check
independent of the thing that made them? Is the trust I've extended a permanent
grant, or something that has to be re-earned? And how would I know the gate
still works, not because nothing fired, but because I checked?**

A note on how to read this. There are five mechanisms below: a reliability
ledger, a one-move revocation, a sampled audit, standing probes, and a target
for the human floor. Each ends with a status, drawn from one of three words:
running, shadow, or design only. I use "design only" for anything I cannot say
runs. All five are design only. What does run in my lab is narrower and is
named where it matters.

---

## A ledger, earned and revocable

The first mistake I made was treating "this class of change is safe to
auto-proceed" as a fact I establish once and then rely on. It isn't a fact.
It's a *balance*, and a balance can be spent and should decay if nothing tops
it up.

So in the design, the trust a pipeline holds is not a flag. It is a ledger kept
per class of change. A change to credentials is a different class from a docs
typo and carries its own balance. Each class sits on a graduated scale
(*revoked, baseline, climbing, authorized*), and where it sits is earned, not
assigned. A class that has not proven itself sits at a conservative baseline
and decays toward it if the evidence stops coming. Status: design only. No
ledger exists today; the grading of changes is a judgement I wrote down.

The criteria matter more than the metaphor, so here they are, still as design.
A person, not the judge, labels an outcome as right or wrong, and does it on a
sample of what a shadow layer recorded, not on every outcome. An ambiguous
case counts against promotion. Evidence expires: only outcomes inside a stated
window count, so a good record from long ago cannot carry a class forever. And
one confirmed wrong auto-proceed suspends the grant for that class. Better
reliability of the judge informs the approval decision. It does not shrink the
blast radius of the action.

Revocation is one move. The design has a single kill switch that drives a
class's balance to zero, so that every change in the class goes back to asking
a person, with no redeploy and no debate. It is lifted deliberately, back to
baseline and never straight back to the authority the class held before: trust
I had to revoke is exactly the trust that should re-earn itself. A grant you
can only give is not governance. A grant you can take back in one move, and
must re-earn, is closer to it. Status: design only. I have no such switch.

---

## Reliability moves yellow toward green, never out of red

The ledger needs a second axis to be safe. Autonomy in my lab is graduated by
blast radius. A **green** change is reversible in place: it proceeds and is
audited. A **yellow** change is stateful or wide: it asks a person. A **red**
change is never autonomous. Those classes are set by what a change can break,
not by how well the judge has done lately.

To be exact about what is true today: the grading into green, yellow and red
is honour system, a judgement written down. Of the red floor, only two things
are mechanised, hooks that block forcing an overwrite of a credential and
destroying a protected machine. The rest of the floor is also a written rule.

The two axes meet in one direction. A long record of right verdicts could move
a class from yellow toward green. No record moves anything out of red. A
perfect score on a credential overwrite does not make the overwrite
autonomous, because the cost of the one miss is not something reliability can
buy back. Evidence only proposes a promotion and a person grants it. That is
the intent; nothing today binds the person's approval to the exact revision
that merges, so it rests on the rule and the audit record. [Four
Blocks](14-four-blocks.md) places the agent corridor that applies the classes,
and [Honest Labels](18-honest-labels.md) says how each rule states its own
enforcement.

---

## The judge cannot audit itself

Here is the principle the design turns on, and the one most often skipped
because skipping it is invisible until an incident: **the thing that makes a
verdict must not be the only thing that checks it.**

The [manifesto](00-agentic-delivery-manifesto.md) states the floor (an agent
must not be its own gate), and it is easy to nod at and quietly violate,
because the violation looks like efficiency. The evaluator that called a change
safe is right there, with all the context, so why not let it confirm its own
work? Because a reviewer with a stake in the answer is not a reviewer. The same
reason the [equivalence engine](04-proving-equivalence.md) keeps the judge
apart from the generator applies to the judge itself.

The shape I borrowed is old: three lines of defence. The first line makes the
decision, the evaluator that says allow or deny. The second monitors the first
without doing its job. The third reviews the verdicts the first line produced.

Here I have to be plain about what "independent" means in a lab with one human
operator. The third line is a different session or a different model. That
gives me a second judgement. It does not give me a separately accountable
owner, because all three lines answer to the same person. As a design intent,
the third line should refuse to compose when it is the same session or the
same model as the evaluator it audits. I have not built that check, so today
the separation is a written rule.

---

## Sample what nobody reviews

Once a class has authority to auto-proceed, most of its decisions happen with
no person near them. That is the leverage. It is also where governance quietly
dies, because a decision nobody looks at could have drifted wrong for months.

You cannot review everything an autonomous system does; if you could, you
would not have needed it. So the design does what audited institutions do with
a population too large to inspect: it samples. A steady fraction of
auto-proceeded decisions is drawn for a person to read whether or not anything
looked wrong, plus a small fixed daily draw so that some minimum of the
auto-path is inspected every day. The same labelled sample would feed the
promotion criteria above. The sample is not there to catch every fault. It is
there so that "we trust the auto-path" stays backed by recent evidence and not
by the mere absence of alarms, the quiet the decision trail's
[zero-alarm](12-the-decision-trail.md) warns about. Status: design only. I do
not run a sampled audit today.

---

## Attack the gate on purpose

Every guard is a claim: *this gate denies the things it should.* A claim you
never test is a hope, and the gate is the highest-value thing to attack,
because if it silently stops denying, everything downstream inherits the
failure and nothing looks wrong.

So the design gives the gate a standing adversary: a resident probe that fires
a seed corpus of the attacks I fear (a prompt-injected instruction, an
untrusted diff carrying a payload, a request shaped like a permitted one but
not) at the live decision path and asserts it still says no. It would re-run
on a schedule, so the day a refactor widens what gets through, the probe
notices before a real adversary does. Status: design only. I have no
adversarial test of the gateway itself. Two hooks were fed fixtures (they blocked what they know and missed most other
routes) and a six-run
injection pilot found nothing, but that tests the model, and what I believe
about the gateway's denials comes from reading how it is built and from a few
real denials in the audit stream, not from attacking it ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)).

---

## A target for the human floor

Some actions need a person. Governance has to say what happens to them,
because the floor has its own failure mode. Escalate too little and the
automation decides things it shouldn't. Escalate too much and you build a queue
that grows faster than anyone answers it, until "a person decides" decays into
"a person approves to clear the backlog", which is the floor collapsing while
looking as if it works.

So the design treats the escalation rate as a governed number with a target,
watched like any other service objective. Too high, and something needs to earn
more authority or the boundary is drawn wrong. Too low, and the boundary has
eroded. The queue itself is a surface in [the control
room](19-the-control-room.md), the decision inbox, where each answer becomes its
own recorded verdict. That the inbox exists is one thing; that a target is set
and watched is not. Status: design only. I have no escalation-rate target.

---

## What I'm learning in the lab

- **Nothing in this essay is running as a mechanism.** What binds today is the
  gateway's grants, its command check, the denial of known secret paths, my
  approval for a short list of commands, and two hooks. Beyond that list, whether
  to ask a person is only observed or judged. The rest of this essay is
  what I think the next layer should be, and I may be wrong about it.
- **I have no evidence the ledger would beat something simpler.** A plain,
  hand-kept list of what may auto-proceed might do the same job with far less
  machinery. I have not compared the two. One mission record is published, with no
  cost, so it cannot settle the comparison.
- **One operator limits every independence claim.** A second session or model
  catches errors the first one makes. It cannot stand in for a second
  accountable person, and I would be overstating it to say otherwise.
- **The person labelling the sample is the weak point.** Promotion rests on
  right-or-wrong labels, and those come from a tired human on a sample. I do
  not yet know how noisy that is.
- **The model is the durable part.** The implementation will be rewritten more
  than once, which is why I am writing the design down first.

There is a curated public snapshot of some of the code. It shows typed
contracts and input validation, not a deployment, and it is not evidence that
any of this runs.

---

## Where this goes

I think teams running autonomous delivery will find that observability was the
easy half. Seeing what a system decided stops being hard once you model
decisions as events. Saying to someone entitled to ask who is accountable for a
class of automated decision, who checks it, how the trust was earned, how fast
it can be revoked and when a person last looked: that is governance, and it is
what turns "the agent did it autonomously" from a confession into something
you can defend.

What I am working toward is autonomy as a balance each class of change holds,
earns and can lose, not a switch I flip once. The first piece I would build is
the sample draw with a person labelling it, because the ledger, the promotion
criteria and the audit all depend on those labels.
