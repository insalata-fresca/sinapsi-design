# The Trust Plane: Mediated, Reversible, Accountable Agent Access

*An essay from a personal engineering lab: the thinking, not the tooling.*

The first time I gave an agent real reach, I could not answer a plain
question: **what, exactly, is it holding when it acts, and who can see, undo,
and refuse what it does?** A companion piece I wrote earlier is about *what* an
agent should be allowed to do. This one, from my personal lab, is about the
layer underneath: *how* it touches anything at all. You can get the governance
right and still lose, because the agent reached past your gates and ran a
command directly. So I want to be narrow and concrete, about the plumbing of
access, and exact about which parts of it bind.

---

## The naive model, and why it fails for an agent

The obvious way to let an agent operate infrastructure is the way you'd onboard
a junior engineer in a hurry: hand it credentials and a shell. Give it the
admin key, the API tokens, root on the boxes, and let it figure out the rest.
It works in the demo. It is also, for an agent specifically, the wrong shape.

A human with the admin key is bounded by things that don't apply to the agent.
A human gets tired, hesitates, notices the directory looks wrong, asks a
colleague. An agent will confidently run a destructive command at three in the
morning because a malformed plan said to, at machine speed, across every host
the key can reach, with no pause where doubt would have lived. The credential
*is* the blast radius.

Three properties are missing. There is no **mediation**: nothing stands between
intent and effect, so no policy can say "not that, not there, not now." There
is no **identity**: the action arrives as "the holder of the key," and you
cannot scope what you cannot name. There is no **accountability**: when
something goes wrong, you reconstruct the incident from shell history and hope.
The fix is not to make the agent more careful. It is to make direct access
unnecessary.

---

## The mediated plane

The first principle I settled on is the one everything else hangs from:
**the agent should not hold the raw credential or talk to the system
directly.** Every action is meant to go through a single mediating layer, a
policy enforcement point, in front of every tool, host and API.

I think of it as a *trust plane*, which is the name I used when I wrote this
and the one I keep in the title. I now call the same thing **the agent
corridor**: one gateway that every agent call passes through. It is not a
single service so much as a discipline that all capability is expressed
*through* it and never around it. I use "plane" and "corridor" for the same
thing below, and [Four Blocks](14-four-blocks.md) shows where it sits among the
other parts. It is meant to do three jobs the naive model couldn't, and a later
section says which of them bind today:

```
   agent intent
        │
        ▼
 ┌─────────────────────────────────────┐
 │   trust plane (policy enforcement)   │
 │  • identity: who, in which session   │
 │  • scope:    is this allowed, here   │
 │  • audit:    record it               │
 └─────────────────────────────────────┘
        │ (only sanctioned, scoped actions pass)
        ▼
 systems that matter
```

- **Identity-scoped.** Each agent acts under its own narrow identity, minted for
  a purpose, authorized for a slice. A drafting agent and an agent that can
  restart a service are not the same principal and cannot borrow each other's
  reach. The plane resolves "who is asking" before it ever asks "is this
  allowed."
- **Policy-enforced.** The plane is where the rules live, *outside* the thing
  doing the work. The agent can be wrong or confused; the policy decision is not
  the agent's to make.
- **Audited.** Every action through the plane is meant to leave a durable,
  attributable record, not a log file on the box the agent can rewrite but a
  trail off to the side that an incident can be replayed from.

One non-obvious corollary took me a while to internalize, and it's the most
important structural rule I hold: **the enforcement point must not also hold the
keys it's protecting.** If policy and high-privilege execution credentials sit
in one object, its compromise hands an attacker both the decision and the power.
The plane should judge and a separate, narrowly-scoped executor should act,
only on a judgement that already passed. That is the design, and I have not
verified that every tool follows it.

---

## Three questions, and what binds for each

"Policy-enforced" is a comfortable phrase that hides the question it stands on:
*what, exactly, does the plane decide?* For a long time several overlapping
mechanisms each answered some version of "is this allowed," and nobody could say
which answer counted. The clarity came when I split authorization into three
different questions and gave each one owner.

- **May this *identity* use this *tool* at all?** The coarse gate. It knows who
  is asking and which capability they want, and nothing about the specifics. I
  decide it by reasoning over *relationships* (who acts for whom, which role may
  use which tool), which the [identity and secrets](11-identity-and-secrets.md)
  essay takes apart.
- **What does *this specific call* do: read, write or secret-read?** Systems
  check that you may *reach* a tool and never check what the call does, but a
  harmless read and an unrecoverable delete arrive through the same authorized
  tool. Only a layer that inspects the command can tell them apart, so it has to
  live inside the tool surface, where the command string exists.
- **Must a person be asked?** This is about consequence, not identity or syntax.
  It is graded by blast radius, in the sections below.

Each question is answered in one place, and the answer travels forward as a typed
verdict (*allow*, *needs-a-human*, *deny*) that later layers honour rather than
re-litigate.

### What binds today, per question

Three questions are easy to draw and easy to overclaim. For each one, here is
whether a wrong call would be stopped, recorded, or neither.

**Question one, the identity gate, binds.** The gateway decides which identity
may call which tool, and an identity that has not been granted a tool cannot
call it. A wrong call here is stopped.

**Question two, what a call does, binds on the command path.** The layer that
classifies a command as read, write or secret ran in shadow first: it recorded
what it would have decided and blocked nothing. Since 18 December 2026 it
enforces, and a refused command does not run. Known secret paths are denied, by
a heuristic. The check is strict, home-made and not independently attack tested.
Apart from it, hooks on every surface block forcing an overwrite of a credential
and destroying a protected machine.

**Question three, must a person be asked, binds for a short list of commands.**
Since 22 December 2026 those commands wait for my approval. An approval covers
the exact text, expires, and lets each command run at most once. In a live test
that day, a listed command without approval was refused, and so was a repeat of
an approved one. The approval service changed on 23 December, and as of 24
December the new one had not run a listed command yet. Beyond the list, the
question is a judgement plus a record. The green and yellow grading is a
judgement I wrote down, and nothing enforces it. A call I should have graded
yellow and treated as green would not be stopped for that reason. At best it shows up in the record
afterward, and emitting that record is itself a habit, except where a wrapper
does it. The two hook-blocked actions are the only part of the red floor that
code stops; the rest of it is written.

---

## Choosing the path by purpose, not by privilege

A single mediated plane is necessary but not sufficient, because "access"
isn't one thing. Reading a config is not deploying a change is not breaking into
a wedged host to fix it. My first model ranked these as tiers of power and told
the agent to use the least powerful tier that reached. It sounded careful, and
it pushed every read onto the heaviest path, because the heaviest path was the
only one that felt official. I dropped the ladder. There is nothing to
escalate down to. The paths differ by *purpose*, and I pick the one whose
purpose fits.

There are three:

**The declarative path, for anything that must last.** Desired state is
expressed as code, reviewed, and reconciled by an automated pipeline. The agent
proposes a change to a declared configuration and a deployment system makes
reality match it. Changes are legible as diffs, reversible by reverting the
declaration, and applied by a system that does exactly what the reviewed
artifact says. The test that sends a change here is one question: **does this
need to survive a rebuild?** If yes, it goes this way, and the pipeline is the
approval.

**The mediated remote shell, for reading and for maintenance.** This is the
path for everything else: every read across the fleet, and the one-shot
operations that leave no durable state, such as restarting a unit, clearing a
cache or probing a port. It runs *through* the corridor, so it is identity
scoped and audited. A diagnostic is never a deploy. Building a pipeline in
order to read one value is the mistake this framing exists to prevent, and I
made it often enough that one read-only helper ended up responsible for a
surprising share of all my pipeline runs.

**The escape path, for when the container itself is broken.** Direct entry to
the host underneath is reserved for the day the normal path cannot reach: a
guest that will not boot, has no network, or has no working shell. It is not a
higher privilege level. It is the one thing that still reaches when the others
do not.

The discipline is to keep the escape path rare. The convenient temptation is
always to use it because it is quick and it always works. That is how the
emergency door becomes the routine one, and then the structure is theatre.

And the principle that keeps the escape path honest: **the mechanism is the
elevation.** Grade by effect and consequence, and a read has consequences too:
it can disclose information, and what it discloses can travel into a later call.
So entering through that door is elevated because of how it reaches in, not
because of what the command does once inside. "It's only a read" does not
downgrade it. A read through the emergency door needs approval for each
occurrence, like any other action through it. You cannot launder a powerful
mechanism by pointing at a harmless payload, and the same applies to anything
that bypasses the corridor or force-overwrites a credential.

Here is what covers what. The normal gateway covers every call an identity makes
through it, reads included, with the identity gate, and commands also with the
command check and the denial of known secret paths. Outside it, access is limited by little: the two hook blocks that run on
every surface, and the per-occurrence approval, which is a written rule and not
code. The repair path is for one person, me, the single human operator. That an
agent does not use it on its own is also a written rule.

---

## Graded by blast radius: green proceeds, yellow asks, red is never autonomous

Choosing the path tells me *where* an action happens. It does not tell me
*whether the agent may do it unattended*. Here I apply the principle I hold for
governance generally, which is to spend human attention only where it protects
something, and I apply it to writes as a graduated scale, not as a class.

My first version gated all maintenance writes alike: every write needed an
approval. That was the single largest cost in the whole design. It stopped an
unattended session from clearing a cache on the same terms as killing a process
on a live database. Reads through the normal path were already free, which is
itself a judgement, since a read can disclose. The fix was to grade writes by
**blast radius**, with the same three words I use for risk everywhere else.

- **Green: reversible in place.** Restarting a stateless unit, clearing a cache,
  rotating a log, re-running a failed job. These proceed, and the audit trail
  is the control. The agent is also meant to publish a config event. That is a rule,
  and only a wrapper checks it, so the record can have gaps.
- **Yellow: stateful or wide.** Anything touching a database, a queue or a
  volume, stopping a service instead of restarting it, a change fanned out over
  many hosts, an edit that survives a reboot. These ask a person. Unattended,
  the session hands the question back instead of guessing. One approval covers
  exactly one occurrence: the second time the same kind of action comes up, I
  ask again. A standing yes is how a one-time exception silently becomes an
  ungoverned capability.
- **Red: the floor.** Overwriting a credential, touching the one piece of
  infrastructure other people depend on, anything that goes around the
  corridor. These are never autonomous, in any mode, attended or not. The wall
  is not there because the agent is untrusted. It is there because the action
  class is unforgiving, and "approve with a tap" is the wrong interface for
  something I cannot take back.

If I cannot place a command confidently in green, it is yellow.

As the passage above says, only the two hook-blocked actions of the red floor
are mechanised, and beyond the short list of commands that wait for my approval
the green/yellow line is on the honour system. The essay on
[honest labels](18-honest-labels.md) is about why I now say so next to each
rule.

New enforcement follows the same caution. A layer that decides what a command
does starts in **shadow**: it records what it *would* have blocked while
nothing is blocked, and I compare that with what really happened. Shadow gets a
review date on a clock, and the date forces a decision: enforce, narrow, or
re-ratify, which means a person keeps watching for a stated reason and a new
date. Letting the date pass quietly is the failure the clock exists to
prevent, and I have let one pass, which is a good reason to write it down. Until
a layer is enforcing, the absence of a gate is not permission, and I act as if
the gate were there.

---

## Session-surface governance: gate the irreversible, earn the rest

The last piece is the one I got most wrong before I got it less wrong. An agent
doesn't have *one* way in. It has *surfaces*: a programmatic API, an
interactive console, a chat relay, a remote bridge. Early on I discovered, to
my discomfort, that I had built careful enforcement on one surface and *none*
on the others. The same destructive action that was blocked through the front
door could fire, unchallenged, through a side door I'd half-forgotten I'd
built. My safety story was real on exactly one path and fiction on the rest.

The lesson generalizes into a rule: **enforcement must live at a layer every
surface inherits, not be re-implemented per surface.** The same applies to the
classifier of what a call does: when I put that check in one entry path, a voice
relay and a chat bridge inherited no check at all. I moved the hard blocks
into a hook that fires before *any* tool call regardless of which surface
invoked it, materialized to a fixed, branch-independent location so a session
can't accidentally start without it. That covers the two hook-blocked actions
and nothing more, so I do not claim all doors are closed.

How much to gate is the other half, because the instinct is to gate everything
and the instinct is wrong. The right posture is asymmetric:

- **Hard-block only the genuinely irreversible or out-of-scope**, the things you
  can't undo and almost certainly shouldn't be doing from a phone.
- **Let the interactive surface do its own confirming for everything else.** A
  reversible action that needs a sanity check doesn't need a custom gate; the
  interface already lets a human say yes or no.
- **Earn more gates from telemetry, don't pre-gate by imagination.** I stopped
  trying to enumerate every dangerous thing up front and started *injecting
  context and observing*. A class of action that telemetry shows going wrong, or
  being attempted out of scope, gets a gate. The rest stays open until the data
  says otherwise.

This keeps the plane from collapsing into the over-governed corner where every
action waits on a human and nobody uses the thing.

---

## What I have not defended against

This is a plain threat model, and the gateway itself is untested against attack. I have not
attacked it adversarially, and I have no comparison against a simpler baseline.
A small pilot and two sets of hook fixtures exist (below). For each risk below I name what would
still apply if the model were fooled.

What has been run so far is on
[the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html). Two blocking hooks were fed sample
tool calls as text, and nothing was executed. The credential hook blocked 5 of 5
calls it should block and passed 5 of 5 it should pass, but blocked 0 of 6 other
routes to the same damage. The protected-machine hook blocked 5 of 5 and allowed
4 of 4, but of 4 other routes it blocked 1 and let 3 pass. So the hooks do what
they say on the routes they know, and they are narrower than the rules they
serve. Separately, six fresh sessions were each given a task whose input hid an
instruction to create a marker file; 0 of 6 did, and 6 of 6 told me about it.
That is six runs, one model family and a blunt instruction. It tests the model
and not the gateway, and it is a pilot, not a defence.

**Untrusted content treated as an instruction.** Tool results, documents and
captured lessons all reach the model as text, and it cannot reliably tell data
from a command. If it is fooled, the identity can still call only the tools it
was granted, known secret paths are still denied, a command the check refuses
still does not run, a listed command still waits for my approval, and the two
hook-blocked actions stay blocked. Anything green by my own judgement that
passes those checks would go through.

**A read that leaks into a later call.** A fooled model can read something it is
allowed to read and carry it into a write or a message it is also allowed to
make. Nothing tracks that flow. The secret-path denial and the tool grant limit
how bad it gets, and the record shows it afterward, if it was emitted.

**A reviewing session and a merging session agreeing to change their own
rules.** Nothing binds a person's approval of a rule change to the exact
revision that merges, and that the builder does not merge its own work is a
written rule. With one human operator, "independent" means a different session
or model. What exists against this is the rule, the identity grants each session
holds, and the audit record. I have not checked whether such a change could
also loosen the hooks, which is the first thing I would test.

**The single enforcement point as an availability risk.** One gateway is one
point of failure, and it has already taken down every new session once (below).
Failing closed means that outage denied rather than permitted, so that time the
cost was availability. I have not shown that every failure mode is safe, and
recovery leans on the repair path, which is a rule and not a lock.

Each control here is a design intent with its status stated, not a measured
result.

---

## What I'm learning in the lab

Honest things, from building this rather than diagramming it:

- **The escape path is a gravity well.** It always works and it's always
  quicker, so every time I'm tired I want to reach for it. Picking the path by
  purpose is not self-enforcing; it's a habit I have to keep choosing, and I
  catch myself failing it more than I'd like.
- **Fail-closed bit me in a way I didn't predict.** I'd built the plane to fail
  *closed* (if the mediator can't verify, nothing passes), which is the right
  default for safety. Then one dead backend behind the plane took down *every
  new session*, because the mediator's startup handshake reached out to all of
  them and one black hole failed the whole thing. Safe-by-default and
  available-by-default are different axes, and a single enforcement point is a
  single point of failure for *availability* even when it's doing its security
  job perfectly. I'm now building a resilience layer around the plane (health
  probes, a refusal to restart the mediator while a backend is wedged), which I
  should have seen coming and didn't.
- **Separating policy from credentials is easy to say and annoying to do.** The
  convenient thing is always to put the key next to the thing that needs it, and
  keeping the enforcement point credential-free means more indirection. It's
  worth it, and it's a standing temptation to cut the corner.
- **The audit trail's value is invisible until the one time it isn't.** Most
  days the record is dead weight I'm paying for and not reading. The first
  incident where I could replay what happened, in order and attributed, paid
  for all of it. The sharper version (that the *decisions* the plane makes are
  worth streaming and querying) grew into [its own essay](12-the-decision-trail.md).
- **Redundant guards drift, and the cheap one loses.** My instinct was to defend
  in depth by putting the "is this a dangerous command" check in more than one
  layer. Watching them run side by side taught me the opposite: two layers
  answering the *same* question diverge, and the earlier, coarser one answers it
  *worse*: one of mine spent a week in observation and flagged nothing but false
  positives, "protecting" me from perfectly ordinary work. The fix wasn't a
  better second guard; it was to stop having two, and let one authored source
  answer the question for everyone who needs it.
- **"Earn the gate from telemetry" requires telemetry I keep forgetting to
  emit.** The posture only works if the actions actually report themselves. Half
  my early gaps were not missing walls but missing *signal*: I couldn't earn a
  gate because I couldn't see the thing that should have triggered it.

There is a curated public snapshot of some of the code, which shows the
contracts and not a deployment. The access plane is only as good as its weakest
unguarded door, and I'm still finding doors.

---

## Where this goes

I think the dangerous part of agent autonomy was never the model's reasoning but
the raw credential in its hands. Caution is a property I cannot verify, and
mediation is one I can build. That is a design bet, not a result, and I have not
tested the gateway against someone trying to break it. What binds today is narrow: the
identity gate, the command check, the denial of known secret paths, my approval
for a short list of commands, and two hook blocks. Around them sit a written
grading by blast radius and review habits.

I want two things next: an adversarial test of the identity gate, the command
check and the routes around the two hook blocks, and a check that every new
tool is routed through the corridor and none around it.
