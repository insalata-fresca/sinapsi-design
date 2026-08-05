# The Trust Plane: Mediated, Reversible, Accountable Agent Access

*An essay from a personal engineering lab — the thinking, not the tooling.*

A companion piece I wrote earlier is about *what* an agent should be allowed
to do, advancing in stages as autonomy and accountability climb together.
This one is about the layer underneath that: *how* it touches anything at all.
You can get the governance philosophy exactly right and still lose, because
the agent reached past your gates and ran a command directly. So I want to be
narrow and concrete here, about the plumbing of access.

The lab exists to answer questions with my hands. The question behind this
paper is uncomfortable and unavoidable the first time you give an agent real
reach: **what, exactly, is it holding when it acts — and who can see, undo,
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
- **No accountability.** When something goes wrong — and with an agent it will —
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
directly.** Every action goes through a single mediating layer — a policy
enforcement point — that sits in front of every tool, every host, every API.

I think of it as a *trust plane*: not a single service so much as a discipline
that all capability is expressed *through* the plane and never around it. The
plane does three jobs that the naive model couldn't:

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
  record. Not a log file on the box the agent can rewrite — an append-only
  trail off to the side, the kind you can replay an incident from.

One non-obvious corollary took me a while to internalize, and it's the most
important structural rule I hold: **the enforcement point must not also hold the
keys it's protecting.** The layer that decides "is this allowed" should be
separate from the layer that *can do the dangerous thing*. If you colocate
policy with high-privilege execution credentials, you've built a single object
whose compromise hands an attacker both the decision and the power — maximum
trust sitting on maximum blast radius. Keep them apart. The plane judges; a
separate, narrowly-scoped executor acts, and only on a judgement that already
passed.

---

## One question, three answers: the shape of the policy

"Policy-enforced" is a comfortable phrase that hides the question it's standing
on: *what, exactly, does the plane decide?* For a long time I let several
overlapping mechanisms each answer some version of "is this allowed," and the
result was the worst of both worlds — the same question answered in three
places, three ways, and nobody able to say which answer actually counted. The
clarity came the day I stopped treating authorization as one vague question and
split it into three that are genuinely different, and gave each exactly one
owner.

- **May this *identity* use this *tool* at all?** The coarse gate: it knows who
  is asking and which capability they want, and nothing about the specifics. I
  decide it by reasoning over *relationships* — who acts for whom, which role may
  use which tool — rather than a flat list, for reasons the [identity and
  secrets](11-identity-and-secrets.md) essay takes apart in full. The point here
  is only that this question is about *identity × capability*, and stops there.
- **Is *this specific command* a read, a write, or a secret-read?** The question
  almost everyone skips. Systems check that you may *reach* a tool and never
  check what the call actually *does* — but a harmless read and an
  unrecoverable delete arrive through the very same authorized tool. Only a layer
  that inspects the command itself, and classifies its *effect*, can tell them
  apart. That layer has to live inside the tool surface, because it is the only
  place the command string exists to be read.
- **Does this effect need the human, or is it in the never-unattended set?** The
  last question is about consequence, not identity or syntax: reversible things
  flow, mutating things ask, and a small floor of catastrophic effects is refused
  outright. It's the gradient the next two sections describe.

The rule that makes this hold together: **each question is answered in exactly
one place, and its answer travels forward as a typed verdict** — *allow*,
*needs-a-human*, *deny* — that later layers honour rather than re-litigate. They
*can't* be collapsed into one check even if you wanted to: the identity layer
can't see the command, the command layer runs after identity is already resolved
and can't see who's asking, and the human-floor lives on a surface the others
don't. Three questions, three owners, one verdict flowing through.

And the corollary that cost me real embarrassment before I learned it: the layer
that decides "what does this command do" must sit at the **shared choke point
every client passes through**, not inside any one client. The moment I put that
check in a single entry path, the other paths — a voice relay, a chat bridge,
anything reaching the same tools a different way — inherited *no* check at all. A
guard only the front door has is a guard the side doors don't, which is the same
lesson as the session-surface section below, arriving one layer earlier.

---

## Tiered by power: the least-powerful path that reaches

A single mediated plane is necessary but not sufficient, because "access" isn't
one thing. Reading a config is not deploying a change is not breaking into a
wedged host to fix it. Treating them identically means either over-gating the
trivial or under-gating the dangerous. So I tier access by *power*, and I hold
one rule above the others: **use the highest — least-powerful — tier that does
the job, and escalate only when the tier above genuinely can't reach.**

Three tiers, from least to most powerful:

**Tier 1 — the canonical, declarative path.** The default for *every* routine
change. Desired state is expressed as code, reviewed, and reconciled by an
automated pipeline — the agent proposes a change to a declared configuration,
and a deployment system makes reality match it. This is the safest tier
precisely because it is the most constrained: changes are legible as diffs,
reversible by reverting the declaration, and applied by a system that does
exactly what the reviewed artifact says and nothing else. If a change *can* go
this way, it *must*.

**Tier 2 — the sanctioned mediated escape-hatch.** A first-class layer for the
things the canonical path doesn't cover: reads across the fleet, and the
special or one-off operations no declarative recipe exists for yet. Crucially,
this still runs *through* the trust plane — it is mediated, identity-scoped, and
audited. It is not "drop to a shell." It's the legitimate way to reach broadly
when the declarative path can't, without leaving the plane.

**Tier 3 — glass-break.** Direct, god-mode entry to a host. The last resort,
used only when something is *wrong* and Tiers 1 and 2 genuinely can't reach it —
a host so broken the mediated layer can't get in. This tier is not a faster
path; it's an emergency one.

The discipline that makes the tiering work is the one in the rule above:
reaching for a lower, more-powerful tier *as a shortcut* is the exact drift
this structure exists to prevent. The convenient temptation is always to break
glass because it's quick and it always works. That's how god-mode becomes the
routine path, and once it's routine the whole tiered structure is theatre.

And the principle that keeps Tier 3 honest: **the mechanism is the elevation.**
A glass-break access is elevated *because of how it reaches in* — not because of
what the command happens to do once inside. "It's only a read" does not
downgrade it; reading through the god-mode door is still a god-mode action,
audited and approved as one. You don't get to launder a powerful mechanism by
pointing at a harmless payload. The same applies to anything that bypasses the
plane itself, or that force-overwrites a credential: the act of going around
the trust plane is the elevated thing, independent of intent.

---

## Reads free, writes per-occasion, irreversible walled

Tiering by power tells you *which path*. It doesn't yet tell you *what needs
approval*. Here I apply the same principle I hold for governance generally —
spend human attention only where it's actually protecting something — to the
access plane specifically.

The gradient I land on:

- **Reads are free.** Within the mediated plane, reading state requires no
  approval. A read is reversible by definition — it changes nothing — and
  asking a human to approve "look at this file" trains them to approve without
  reading, which is the failure I care about most. Free reads are not laxity;
  they are how you keep human attention available for the moments that matter.
- **Writes are approved per occasion.** A state-mutating action through the
  escape-hatch tier needs an explicit, *per-occurrence* approval — for *this*
  action, against *this* target, *now*. Not a blanket "the agent may write."
  And one approval authorizes exactly one occurrence: the second time the same
  kind of action comes up, you ask again. A standing yes is how a one-time
  exception silently becomes an ungoverned capability.
- **The irreversible is walled.** Some actions don't get an approval prompt at
  all on the interactive surface — they're simply blocked, because "approve or
  deny with a tap" is the wrong interface for an action you can't take back.
  Deleting the wrong thing, touching the one piece of infrastructure that other
  people depend on, force-overwriting a key — these are walled off and require a
  deliberate, high-friction, out-of-band path. The wall isn't there because the
  agent is untrusted; it's there because the *action class* is unforgiving.

There's a deeper symmetry here with the companion essay's keystone. Control is
reversibility plus review plus scope — and the access plane is where you
*operationalize* exactly that. Reads are reversible, so they flow. Writes are
reviewable per occasion, so they pass under review. The irreversible and the
out-of-scope hit a wall. The plane is the keystone principle made into
plumbing.

---

## Session-surface governance: gate the irreversible, earn the rest

The last piece is the one I got most wrong before I got it less wrong. An agent
doesn't have *one* way in. It has *surfaces* — a programmatic API, an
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
  the correct answer on an interactive surface — the things you can't undo and
  almost certainly shouldn't be doing from a phone.
- **Let the interactive surface do its own confirming for everything else.** A
  reversible action that just needs a sanity check doesn't need a custom gate;
  the interface already lets a human say yes or no. Building a bespoke prompt
  for it adds friction and audit weight for no safety gain.
- **Earn more gates from telemetry, don't pre-gate by imagination.** This is the
  inversion that mattered. I stopped trying to enumerate every dangerous thing
  up front and instead started *injecting context and observing*. Gates get
  *earned* by evidence — a class of action that telemetry shows actually goes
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

- **The escape-hatch tier is a gravity well.** It always works and it's always
  quicker, so every time I'm tired I want to reach for it. The discipline of
  "least-powerful path that reaches" is not self-enforcing; it's a habit I have
  to keep choosing, and I catch myself failing it more than I'd like.
- **Fail-closed bit me in a way I didn't predict.** I'd built the plane to fail
  *closed* — if the mediator can't verify, nothing passes — which is the right
  default for safety. Then one dead backend behind the plane took down *every
  new session*, because the mediator's startup handshake reached out to all of
  them and one black hole failed the whole thing. Safe-by-default and
  available-by-default are different axes, and a single enforcement point is a
  single point of failure for *availability* even when it's doing its security
  job perfectly. I'm now building a resilience layer around the plane — health
  probes, a refusal to restart the mediator while a backend is wedged — which I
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
  collect on it rarely and enormously. The sharper version of the lesson — that
  the *decisions* the plane makes, not just the actions it permits, are the thing
  worth streaming and querying — grew into [its own essay](12-the-decision-trail.md).
- **Redundant guards drift, and the cheap one loses.** My instinct was to defend
  in depth by putting the "is this a dangerous command" check in more than one
  layer. Watching them run side by side taught me the opposite: two layers
  answering the *same* question diverge, and the earlier, coarser one answers it
  *worse* — one of mine spent a week in observation and flagged nothing but false
  positives, "protecting" me from perfectly ordinary work. The fix wasn't a
  better second guard; it was to stop having two, and let one authored source
  answer the question for everyone who needs it.
- **"Earn the gate from telemetry" requires telemetry I keep forgetting to
  emit.** The posture only works if the actions actually report themselves. Half
  my early gaps were not missing walls but missing *signal* — I couldn't earn a
  gate because I couldn't see the thing that should have triggered it.

I'm building a reference implementation of this as I go. It's in progress and
not something I'm pointing anyone at — the access plane is the kind of thing
that's only as good as its weakest unguarded door, and I'm still finding doors.

---

## Where this goes

I think the industry is going to learn, expensively, that the dangerous part of
agent autonomy was never the model's reasoning — it was the *raw credential in
its hands.* The instinct will be to make agents more cautious. That's solving
it at the wrong layer. Caution is a property you can't verify; mediation is a
property you can build. The agent doesn't need to be trustworthy if it
*structurally cannot* act except through a plane that is identity-scoped,
policy-enforced, and fully audited — where the routine flows free, the
mutating asks per occasion, and the irreversible hits a wall.

The endgame I'm working toward is a system where I can hand an agent real reach
and feel calm about it — not because I trust the agent, but because I trust the
*plane*. Where capability lives only on surfaces that are reversible and under
review, the least-powerful path is the default, glass-break is a rare and loud
event, and the next wall gets built the day the telemetry asks for it and not
before.

I don't know how far up that goes. I'm fairly sure the only way to find out is
to build the plane, route everything through it, and watch for the door I
forgot.
