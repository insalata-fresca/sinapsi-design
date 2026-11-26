# The Trust Plane: Mediated, Reversible, Accountable Agent Access

*An essay from a personal engineering lab: the thinking, not the tooling.*

A companion piece I wrote earlier is about *what* an agent should be allowed
to do, advancing in stages as autonomy and accountability climb together.
This one is about the layer underneath that: *how* it touches anything at all.
You can get the governance philosophy exactly right and still lose, because
the agent reached past your gates and ran a command directly. So I want to be
narrow and concrete here, about the plumbing of access.

The lab exists to answer questions with my hands. The question behind this
paper is uncomfortable and unavoidable the first time you give an agent real
reach: **what, exactly, is it holding when it acts, and who can see, undo,
and refuse what it does?**

---

## The naive model, and why it fails for an agent

The obvious way to let an agent operate infrastructure is the way you'd onboard
a junior engineer in a hurry: hand it credentials and a shell. Give it the
admin key, the API tokens, root on the boxes, and let it figure out the rest.
It works in the demo. It is also, for an agent specifically, the wrong shape.

A human with the admin key is bounded by things that don't apply to the agent.
A human gets tired, hesitates, notices the directory looks wrong, asks a
colleague. An agent will confidently run a destructive command at three in the
morning because a malformed plan said to, and it will do it at machine speed,
across every host the key can reach, with no pause where doubt would have
lived. The credential *is* the blast radius, and a raw credential in an agent's
hands is a blast radius with the safety removed.

Three properties are missing, and all three matter:

- **No mediation.** Nothing stands between the intent and the effect. There is
  no point where a policy could say "not that, not there, not now."
- **No identity.** The action arrives as "the holder of the key," not "this
  agent, in this session, acting for this purpose." You cannot scope what you
  cannot name.
- **No accountability.** When something goes wrong, and with an agent it will,
  there's no durable record of who did what, in what order, to which system.
  You're reconstructing an incident from shell history and hope.

So the naive model fails not because agents are reckless but because it gives
them *direct, unaccountable, unscoped* power and relies on judgement they
structurally do not have. The fix is not to make the agent more careful. The
fix is to make direct access impossible.

---

## The mediated plane

The first principle I settled on is the one everything else hangs from:
**the agent never holds the raw credential and never talks to the system
directly.** Every action goes through a single mediating layer, a policy
enforcement point, that sits in front of every tool, every host, every API.

I think of it as a *trust plane*, which is the name I used when I wrote this
and the one I keep in the title. I now call the same thing **the agent
corridor**: one gateway that every agent call passes through. It is not a
single service so much as a discipline that all capability is expressed
*through* it and never around it. I use "plane" and "corridor" for the same
thing below, and [Four Blocks](14-four-blocks.md) shows where it sits among the
other parts. It
does three jobs that the naive model couldn't:

```
   agent intent
        │
        ▼
 ┌─────────────────────────────────────┐
 │   trust plane (policy enforcement)   │
 │  • identity: who, in which session   │
 │  • scope:    is this allowed, here   │
 │  • audit:    record it, immutably    │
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
  doing the work. The agent can be wrong, jailbroken, or confused; the policy
  decision doesn't move, because it isn't the agent's to make.
- **Fully audited.** Every action through the plane emits a durable, attributable
  record. Not a log file on the box the agent can rewrite, an append-only
  trail off to the side, the kind you can replay an incident from.

One non-obvious corollary took me a while to internalize, and it's the most
important structural rule I hold: **the enforcement point must not also hold the
keys it's protecting.** The layer that decides "is this allowed" should be
separate from the layer that *can do the dangerous thing*. If you colocate
policy with high-privilege execution credentials, you've built a single object
whose compromise hands an attacker both the decision and the power: maximum
trust sitting on maximum blast radius. Keep them apart. The plane judges; a
separate, narrowly-scoped executor acts, and only on a judgement that already
passed.

---

## One question, three answers: the shape of the policy

"Policy-enforced" is a comfortable phrase that hides the question it's standing
on: *what, exactly, does the plane decide?* For a long time I let several
overlapping mechanisms each answer some version of "is this allowed," and the
result was the worst of both worlds: the same question answered in three
places, three ways, and nobody able to say which answer actually counted. The
clarity came the day I stopped treating authorization as one vague question and
split it into three that are genuinely different, and gave each exactly one
owner.

- **May this *identity* use this *tool* at all?** The coarse gate: it knows who
  is asking and which capability they want, and nothing about the specifics. I
  decide it by reasoning over *relationships* (who acts for whom, which role may
  use which tool) rather than a flat list, for reasons the [identity and
  secrets](11-identity-and-secrets.md) essay takes apart in full. The point here
  is only that this question is about *identity × capability*, and stops there.
- **Is *this specific command* a read, a write, or a secret-read?** The question
  almost everyone skips. Systems check that you may *reach* a tool and never
  check what the call actually *does*, but a harmless read and an
  unrecoverable delete arrive through the very same authorized tool. Only a layer
  that inspects the command itself, and classifies its *effect*, can tell them
  apart. That layer has to live inside the tool surface, because it is the only
  place the command string exists to be read.
- **Does this effect need the human, or is it in the never-unattended set?** The
  last question is about consequence, not identity or syntax. It is graded by
  blast radius: reversible things proceed and are audited, stateful or wide
  things ask, and a small floor of catastrophic effects is never autonomous.
  It's the gradient the next sections describe.

The rule that makes this hold together: **each question is answered in exactly
one place, and its answer travels forward as a typed verdict** (*allow*,
*needs-a-human*, *deny*) that later layers honour rather than re-litigate. They
*can't* be collapsed into one check even if you wanted to: the identity layer
can't see the command, the command layer runs after identity is already resolved
and can't see who's asking, and the human-floor lives on a surface the others
don't. Three questions, three owners, one verdict flowing through.

And the corollary that cost me real embarrassment before I learned it: the layer
that decides "what does this command do" must sit at the **shared choke point
every client passes through**, not inside any one client. The moment I put that
check in a single entry path, the other paths (a voice relay, a chat bridge,
anything reaching the same tools a different way) inherited *no* check at all. A
guard only the front door has is a guard the side doors don't, which is the same
lesson as the session-surface section below, arriving one layer earlier.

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
elevation.** Entering through that door is elevated because of how it reaches
in, not because of what the command does once inside. "It's only a read" does
not downgrade it. Reading through the emergency door is still an emergency-door
action, approved per occurrence and audited as one. You cannot launder a
powerful mechanism by pointing at a harmless payload. The same applies to
anything that bypasses the corridor itself, or that force-overwrites a
credential: going around is the elevated act, whatever the intent.

---

## Graded by blast radius: green proceeds, yellow asks, red is never autonomous

Choosing the path tells me *where* an action happens. It does not tell me
*whether the agent may do it unattended*. Here I apply the principle I hold for
governance generally, which is to spend human attention only where it protects
something, and I apply it to writes as a graduated scale, not as a class.

My first version gated all maintenance writes alike: every write needed an
approval. That was the single largest cost in the whole design. It stopped an
unattended session from clearing a cache on the same terms as killing a process
on a live database. Reads were already free. The fix was to grade writes by
**blast radius**, with the same three words I use for risk everywhere else.

- **Green: reversible in place.** Restarting a stateless unit, clearing a cache,
  rotating a log, re-running a failed job. These proceed, and the audit trail
  is the control. The agent also publishes a config event, so the record of the
  change is complete.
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

I should be honest about how much of this is enforced. Parts of the red floor
are mechanised by hooks (overwriting a credential, destroying a protected
machine) and the rest is on the honour system. The split between green and
yellow is a judgement I make and write down, and no hook classifies blast
radius yet: today a tool separates reads from writes and stops there. So the
green/yellow line is on the honour system, and the essay on
[honest labels](18-honest-labels.md) is about why I now say so next to each
rule.

New enforcement follows the same caution. A layer that decides what a command
does starts in **shadow**: it records what it *would* have blocked while
nothing is blocked, and I compare that with what really happened. Shadow gets a
review date on a clock, and the date forces a decision: enforce, narrow, or
re-ratify. Letting the date pass quietly is the failure the clock exists to
prevent, and I have let one pass, which is a good reason to write it down. Until
a layer is enforcing, the absence of a gate is not permission, and I act as if
the gate were there.

There is a symmetry with the companion essay's keystone. Control is
reversibility plus review plus scope, and the access plane is where I
*operationalize* it. Reads and green writes are reversible, so they flow.
Yellow writes are reviewed per occasion. The irreversible and the out-of-scope
hit a wall. The plane is the keystone principle made into plumbing.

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
surface inherits, not be re-implemented per surface.** I moved the hard blocks
into a hook that fires before *any* tool call regardless of which surface
invoked it, materialized to a fixed, branch-independent location so a session
can't accidentally start without it. One enforcement point, all doors.

But the part I want to dwell on is *how much* to gate, because the instinct is
to gate everything and the instinct is wrong. The right posture is asymmetric:

- **Hard-block only the genuinely irreversible / out-of-scope.** The wall is
  reserved for the small set of action classes where "deny with no recourse" is
  the correct answer on an interactive surface: the things you can't undo and
  almost certainly shouldn't be doing from a phone.
- **Let the interactive surface do its own confirming for everything else.** A
  reversible action that just needs a sanity check doesn't need a custom gate;
  the interface already lets a human say yes or no. Building a bespoke prompt
  for it adds friction and audit weight for no safety gain.
- **Earn more gates from telemetry, don't pre-gate by imagination.** This is the
  inversion that mattered. I stopped trying to enumerate every dangerous thing
  up front and instead started *injecting context and observing*. Gates get
  *earned* by evidence: a class of action that telemetry shows actually goes
  wrong, or actually gets attempted out of scope, gets a gate. The rest stays
  open until the data says otherwise. You add walls where the system shows you
  it needs them, not where your anxiety guesses they might belong.

This keeps the plane from collapsing into the over-governed corner where every
action waits on a human and nobody uses the thing. Gate the unforgiving; watch
the rest; let the telemetry, not the imagination, tell you where the next wall
goes.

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
  convenient thing is always to put the key next to the thing that needs it.
  Keeping the enforcement point credential-free means more moving parts, more
  indirection, more "why is this here and not there." It's worth it, and it's a
  standing temptation to cut the corner.
- **The audit trail's value is invisible until the one time it isn't.** Most
  days the durable record of every action is dead weight I'm paying for and not
  reading. The first incident where I could replay exactly what happened, in
  order, attributed, paid for all of it at once. You build it on faith and
  collect on it rarely and enormously. The sharper version of the lesson (that
  the *decisions* the plane makes, not just the actions it permits, are the thing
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

I'm building a reference implementation of this as I go. It's in progress and
not something I'm pointing anyone at. The access plane is the kind of thing
that's only as good as its weakest unguarded door, and I'm still finding doors.

---

## Where this goes

I think the industry is going to learn, expensively, that the dangerous part of
agent autonomy was never the model's reasoning. It was the *raw credential in
its hands.* The instinct will be to make agents more cautious. That's solving
it at the wrong layer. Caution is a property you can't verify; mediation is a
property you can build. The agent doesn't need to be trustworthy if it
*structurally cannot* act except through a plane that is identity-scoped,
policy-enforced, and fully audited, where the routine flows free, the
stateful asks a person, and the irreversible is never left to the agent.

The endgame I'm working toward is a system where I can hand an agent real reach
and feel calm about it, not because I trust the agent, but because I trust the
*plane*. Where capability lives only on surfaces that are reversible and under
review, each action takes the path whose purpose fits, the escape path is a rare and
loud event, and the next wall gets built the day the telemetry asks for it and not
before.

I don't know how far up that goes. I'm fairly sure the only way to find out is
to build the plane, route everything through it, and watch for the door I
forgot.
