# Continuous Trust: Governing a Judge You Don't Watch

*An essay from a personal engineering lab: the thinking, not the tooling.*

I run a small lab. It is not a product, not a company, and not anyone's
roadmap. It is where I work out, with my hands, the questions I'm tired of
having opinions about. This one is the sequel to a question I thought I'd
answered. Once I could *see* every decision my system made on an agent's behalf
(the [decision trail](12-the-decision-trail.md)) I assumed the hard part was
done. It wasn't. Seeing a judgement and standing behind it are different things,
and the gap between them is the thing enterprises actually mean when they say the
word *governance*.

The decision trail answers *why was this allowed*. It does not answer the
questions that come the instant you let the system act on more than a toy: **who
is accountable for the judge? Who audits the verdicts, and are they independent
of the thing that made them? Is the trust I've extended a permanent grant, or
something that has to be re-earned? And how would I know the gate still works
(not because nothing fired, but because I *checked*)?** Observability is a
prerequisite for those answers. It is not the answers.

---

## Trust is a ledger, not a grant

The first mistake I made was treating "this class of change is safe to
auto-proceed" as a fact I established once and then relied on. It isn't a fact.
It's a *balance*. Like any balance it can be spent, and it should decay if
nothing keeps topping it up.

So the trust an agent's pipeline holds is not a flag; it's a **ledger, kept
per class of change.** A change that touches the trust-and-credentials plane is
a different class from a docs typo, and it carries its own, independent balance.
Each class sits somewhere on a graduated scale (*revoked, baseline, climbing,
authorized*) and where it sits is **earned, not assigned.** The evidence
proposes and a person grants. Authority to
auto-proceed accrues only from proven reliability: the [decision
trail](12-the-decision-trail.md) said a shadow layer had to bake before it could
enforce; this is what "baked" cashes out to. Every shadow outcome that would
have been right ratchets the class's balance up a notch; a class that hasn't
proven itself sits at a conservative floor and *decays toward it* if the
evidence stops coming.

Two properties make this more than a score. It is **instantly revocable**: a
single kill switch drives any class's balance to zero and every change in that
class goes back to asking, no redeploy, no debate. And revocation is *lifted*
deliberately, back to the conservative baseline, never straight back to the
authority it held before: trust you had to revoke is precisely the
trust you should make re-earn itself. A grant you can only give is not
governance. A grant you can *take back in one move, and must re-earn to get
again,* is.

---

## Reliability moves yellow toward green, never out of red

The scale above is about earned reliability, and it needs a second axis to be
safe. In my lab, autonomy is also graduated by blast radius. A **green** change
is reversible in place: it proceeds and is audited. A **yellow** change is
stateful or wide: it asks a person. A **red** change is never autonomous, in any
mode. Those classes are set by what a change can break, not by how well the
judge has done lately.

The two axes meet in one direction. A long record of right verdicts can move a
class of change from yellow toward green, because the evidence says the judge
handles it. No record moves anything out of red. A perfect score on a
credential overwrite does not make the overwrite autonomous, because the cost of
the one miss is not something reliability can buy back.

And evidence only *proposes* the promotion. A person grants it. The system
never grants itself a capability: a climbing balance puts a card in front of an
operator, and nothing changes until it is answered. The ledger measures. The
person decides. [Four Blocks](14-four-blocks.md) places the agent corridor that
enforces the
classes, and [Honest Labels](18-honest-labels.md) says how each rule states
its own enforcement.

---

## The judge cannot audit itself

Here is the principle the whole layer turns on, and the one I see skipped most
often because skipping it is invisible until an incident: **the thing that makes
a verdict must not be the only thing that checks it.**

The [manifesto](00-agentic-delivery-manifesto.md) states the floor (*an agent
must not be its own gate*), and it's easy to nod at and quietly violate, because
the violation looks like efficiency. The evaluator that decided a change was
safe is right there, it has all the context, why not let it also confirm its own
work? Because a reviewer with a stake in the answer is not a reviewer. The same
reason the [equivalence engine](04-proving-equivalence.md) keeps the judge
separate from the generator applies to the governance of the judge itself.

The shape I borrowed is an old one from risk-bearing organisations: **three
lines of defence.** The first line *makes* the decision: the evaluator that
says allow or deny. The second *monitors* the first without doing its job for
it. The third is **independent audit: a different owner and a different
mechanism**, whose whole purpose is to review the verdicts the first line
produced and answer to no one who has a stake in those verdicts looking good.

And "independent" can't be an aspiration written in a doc; it has to be a
property the system *refuses to run without.* So independence is checked at
wire-up: the audit line will not compose if its owner or its mechanism is the
same as the evaluator it's meant to audit. You cannot accidentally point the
judge at its own homework, because the machine won't start if you do. Each line,
finally, has a **named accountable owner** (not "the platform," a name), because
"who is answerable for this decision" is a question that must have an answer
*before* the decision goes wrong, not one you go looking for after.

---

## Sample the silence you can't review

Once a class earns the authority to auto-proceed, the overwhelming majority of
its decisions happen with no human anywhere near them. That is the point: it's
the leverage. It is also exactly where governance quietly dies, because a
decision no one ever looks at is a decision that could have been drifting wrong
for months.

You cannot review everything an autonomous system does; if you could, you
wouldn't have needed it. So you do what every audited institution does with a
population too large to inspect whole: **you sample.** A steady fraction of
auto-proceeded decisions gets drawn for human eyes regardless of whether
anything looked wrong, plus a small fixed daily draw that guarantees *some*
minimum of the auto-path is inspected every single day, floor included. The
sampled minority is what keeps the un-sampled majority honest, not because the
sample catches every fault, but because a system that knows it is being sampled,
and an operator who keeps their eye calibrated on what the auto-path is actually
doing, is a fundamentally different thing from a black box no one has opened
since the day it was trusted.

The insight that took me longest: the sample is not there to catch the bad
decision. It's there so that *"we trust the auto-path"* remains a sentence backed
by recent evidence instead of by the mere absence of alarms, which, as the
decision trail's [zero-alarm](12-the-decision-trail.md) taught me, is the most
dangerous kind of quiet there is.

---

## Red-team the gate, or you're trusting it on faith

Every guard in this system is a claim: *this gate denies the things it should.*
A claim you never test is a hope. And the gate is the highest-value thing in the
whole design to attack, because if it silently stops denying, everything
downstream inherits the failure and nothing looks wrong.

So the gate gets a **standing adversary**: a continuous red team that fires a
seed corpus of the attacks you actually fear (a prompt-injected instruction, an
untrusted diff carrying a payload, the request that's shaped just like a
permitted one but isn't) at the live decision path, and asserts it still says
no. Not a one-time penetration test whose report is stale the next deploy: a
resident probe that re-runs, so the day a refactor quietly widens what gets
through, the adversary notices before an actual adversary does. A gate that has
never been attacked on purpose is not a gate you've verified. It's a gate you've
assumed.

---

## Put an SLO on the human floor

The [decision trail](12-the-decision-trail.md) ends with the actions that need a
human. Governance has to say what happens to them, because the human floor has
its own, subtler failure mode. Escalate too little and the automation is deciding
things it shouldn't. Escalate too much and you've built a floor no one can
service: a queue of pending approvals that grows faster than anyone answers it,
until "a human decides" degrades into "a human rubber-stamps to clear the
backlog," which is the floor's collapse wearing the costume of the floor working.

So the escalation rate is not left to feel: it's a **governed number with a
target,** watched like any other service objective. Too high and something needs
to earn more authority or the boundary is drawn wrong; too low and the boundary
has quietly eroded. And the queue itself (in my lab, the decision inbox of [the
control room](19-the-control-room.md)) is a first-class surface: a place an
operator sees what is waiting on them and answers *approve* or *reject*, with
each answer becoming its own recorded verdict on the trail, so "who decided this,
and when" is never a mystery. A human floor without a clock on how fast it's
serviced is not a safety mechanism. It's a waiting room with no doctor, and the
patients don't get better while you're not looking.

---

## What I'm learning in the lab

A few honest things, first-person, from building this rather than admiring it on
a slide:

- **Trust that can't be revoked in one move isn't governed, it's just extended.**
  The kill switch, and the rule that a revoked class re-earns from the floor,
  not from where it fell, did more for my willingness to grant authority than
  any amount of up-front analysis. I grant more freely *because* I can take it
  back instantly and cheaply.
- **"Independent audit" is a lie unless the machine refuses to run when it's
  violated.** Written as a principle, it decays the first busy week. Enforced at
wire-up (the system won't start if the auditor and the evaluator share an
owner), it holds, because it stopped depending on anyone remembering.
- **The sample isn't for catching faults; it's for keeping the word "trust"
  honest.** The value isn't the bug the draw occasionally finds. It's that my
  confidence in the auto-path is anchored to something I looked at this week.
- **A gate you don't attack is a gate you're assuming.** Standing red-team probes
  are the cheapest insurance I run and the one I'd have skipped a year ago as
  paranoia. The refactor that quietly widens the gate is not hypothetical.
- **Escalation is a number, not a vibe.** The moment I put a target on it, two
  things I'd been calling "safe" turned out to be either over-asking (friction I
  was proud of) or under-asking (a boundary that had drifted). You cannot govern
  a floor you don't measure.

This layer is the part of my lab where the thinking is furthest ahead of the
code: a governance library I'm growing beside the delivery engine, honest about
being young. I'm writing the model down here because the model is the durable
part; the implementation will be rewritten twice before it's right, and that's
the correct order.

---

## Where this goes

I think the teams running autonomous delivery are about to discover that
observability was the *easy* half. Seeing what a system decided is a solved
problem the moment you decide to model decisions as events. Being able to say, to
someone who is entitled to ask, *who is accountable for this class of automated
decision, who independently checks it, how that trust was earned and how fast it
can be revoked, and when a human last actually looked*: that is governance, and
it is what turns "the agent did it autonomously" from a confession into a
credential.

The endgame I'm working toward is a system where autonomy is not a switch I flip
once and hope about, but a **balance each class of change holds, earns, spends,
and can lose**: audited by something that has no stake in the verdict, sampled
so the trust stays anchored to evidence, attacked on purpose so the gate stays
honest, and floored by a human path with a clock on it. Not so I can watch it
act. So that when it acts without me, the answer to *should it have been allowed
to* was governed before the question was ever asked, and I can prove it to
someone who wasn't there.
