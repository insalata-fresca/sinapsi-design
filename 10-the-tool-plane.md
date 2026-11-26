# The Tool Plane: Treating an Agent's Capabilities as Infrastructure

*An essay from a personal engineering lab: the thinking, not the tooling.*

For a long time, in my lab, the tools my agents used were the one part of
the system I had never designed. **What, exactly, is an agent allowed to
*do*, and who owns the machinery that lets it?** I had answers for the model
and none for that.

The model gets all the attention, but an agent that can only think is an
expensive autocomplete. The moment it becomes useful is the moment it can
*act*, read a file, open a change, send a message, restart a service. That
capability arrives through tools: a layer of adapters between the model and
the systems it touches. And here is the thing I missed for too long: **that
layer is infrastructure.** It has uptime, a blast radius, and an audit story,
or the conspicuous absence of one. It deserves the same ownership, resilience,
and lifecycle discipline I'd never dream of skipping for a database or a load
balancer.

It is rarely treated that way. It is treated as a pile of integrations.

A note on scope. The agent corridor, the gateway every agent call passes
through and the three questions it asks, is the subject of [The Trust
Plane](03-the-trust-plane.md). This essay is about what stands behind that
gateway: the tool adapters, their typed contracts and their lifecycle. I keep
"tool plane" as the title because the adapters and the gateway only make sense
together.

---

## How the tool layer actually accretes

Nobody designs a tool plane. It accretes. You wire up one tool to read a
repository, another for messaging, a third wrapping some API maintained by a
stranger and last touched a year ago. Each arrives as a point integration,
justified on its own, and the sum is never designed. It's just *there*, the
way a garage fills with cables.

The result has three properties, and all three are quietly corrosive.

**It's opaque.** Most of these tools are someone else's code, speaking a
protocol you don't control, acting on your behalf in ways you cannot fully
see. When one misbehaves under load (say, a wrapper that crashes whenever a
client disconnects mid-stream, or leaks orphaned subprocesses because a shutdown
callback never fires), you inherit a failure you didn't write and
can't easily fix.

**It has no audit.** This is the one that should keep you up at night. An
agent changes a live system through a tool, and *nothing records that it
happened*: no event, no durable trace you could replay to reconstruct what
the agent did and why. The tool returns a result, the model moves on, and the
action evaporates into the conversation. When you later ask "what touched
this?", the honest answer is: I don't know, and I can't find out.

**It has no lifecycle.** These tools start when something starts them and die
when something kills them. No managed health, no graceful recovery, no front
door. A restart upstream wedges a live session pinned to a connection that no
longer exists, and the only repair is to tear the whole thing down.

Why this matters more for agents than for ordinary software: **an agent's
tools are its hands.** A service with a flaky dependency degrades; an *agent*
with a flaky, unaudited, unowned tool plane takes real actions on real systems
with no record and no reliability guarantee. The capability is the risk, and
you cannot reason about what the agent is safe to do until you can reason about
the surface it does it through.

---

## The reframe: capabilities are a plane, not a pile

The shift that changed how I build is small to state and large to live by.
Stop thinking of tools as integrations. Think of the whole capability surface
as a **plane**: a first-class layer with an owner, an SLO, an audit contract and
a lifecycle, placed between every agent and every system it can reach.

```
   agents / sessions
        │
        ▼
   ┌──────────────────────────────┐
   │      the tool gateway        │  policy · identity · audit · routing
   └──────────────────────────────┘
        │            │           │
        ▼            ▼           ▼
   owned tool    owned tool   third-party
   (you wrote)   (you wrote)   (wrapped)
        │            │           │
        ▼            ▼           ▼
   ┌──────────────────────────────┐
   │   the systems being acted on  │
   └──────────────────────────────┘
        │
        ▼
   event stream  ◄── writes publish here (by rule)
```

Drawn this way, four questions become unavoidable, each an engineering
commitment, not a configuration toggle: who owns the critical tools; what
every action leaves behind; how a session survives the plane's own failures;
and what sits in front enforcing identity and policy. The rest of this essay
is those four questions, in the order I learned to ask them.

---

## Own the tools that matter

The first instinct, when you need a capability, is to grab an existing tool.
Often that's correct: there is no virtue in re-writing a wrapper for a system you
barely use. But for the tools the agent leans on hardest, "grab an existing
one" is a trap, and I walked into it.

A third-party tool is opaque in exactly the dimensions you most need to
control: its **behaviour** (it does what its author decided, bugs included),
its **audit** (it emits what its author chose, usually nothing), and its
**policy** (it exposes the surface its author shaped, often all or nothing).
For a tool on the critical path, those three aren't nice-to-haves; they're
the whole point.

So my rule now: **own your critical providers.** For the handful of
capabilities an agent uses constantly and consequentially, I write the tool
myself, on a shared internal core, so I control all three. A worked
illustration, invented but true to the shape: the agent works against three
near-identical document-store backends speaking roughly the same operations
with small dialect differences. The accreted approach gives you three
unrelated tools: one yours, two from strangers, each with a different subset
of operations and different silences. The owned approach is one shared core (a
single interface defining the common operations once) with thin per-backend
adapters for the dialects, so every backend has the *same* complete surface,
audit behaviour, and policy hooks. The cost is real: you maintain the core.
The return is that the most-used capability in the system is one you fully
understand and can change.

Owning is not maximalism. Most tools I wrap and leave alone. The discipline is
knowing *which* tools have earned ownership, where opaque behaviour, missing
audit, or uncontrollable policy would actually hurt, and paying for those,
while the long tail stays borrowed.

---

## Every write is an event

This is the commitment I'd keep if I had to throw the rest away.

> **A tool that changes the world and tells no one is an unlogged mutation.
> By rule, every write-capable action emits an event, and a write that
> emitted nothing is a write I cannot account for.**

When I first looked honestly at my own tool plane, *none* of the write-capable
tools emitted anything. Many actions that could mutate live systems,
not one leaving a durable, replayable trace; the only record was buried in a
transcript that would be compacted away. That is not a logging gap. It is an
*accountability* gap, and accountability is what makes autonomy survivable.

The fix is a convention, applied uniformly:

- **Only writes emit.** Reads change nothing and the volume would drown the
  signal. A `get` or `list` is silent; a `create`, `delete`, or `restart`
  emits, and so does a write that failed, because an operation can fail after
  it has already changed something. The trail has to be able to show a partial
  change, so I never read an error as "nothing happened".
- **A stable, redacted envelope.** Every event carries the same shape: what
  tool, what arguments, a one-line summary, the outcome. One consumer can read
  the whole plane. Secrets are stripped before publish; an audit trail
  that leaks credentials is a liability, not an asset.
- **Required by rule, only as strong as its mechanism.** The rule says every
  write emits. Where a thin wrapper does the emitting, the rule is mechanised.
  Elsewhere it is the honour system: nothing checks that the event was sent,
  and if the bus is down the write still completes and the publish failure is
  only logged, so a dead bus cannot wedge the agent's hands. That is a known
  gap: a change can finish with no event ever published. I come back to why the
  label matters in [Honest Labels](18-honest-labels.md).

Three records get blurred here, and they answer different questions. The
**access decision** says whether the call was allowed; the gateway makes it
and it is enforced. The **execution outcome** says what the call did, partial
change included; it belongs to the tool and lives in its own record. The
**change event** is what gets published for other consumers, such as the
materialisers that render state documents. Only the third depends on the bus,
so the third is the one I know can be missing after a write that did happen. I
have not tested whether the other two survive every failure. A missing change
event is not evidence that nothing changed.

The cleanest way to make this *uniform* rather than *aspirational* is to put
it in one place, a thin wrapper every write tool wears, so emission is a
property of the plane, not a thing each tool author remembers (or forgets).
The aim is that **every consequential action the agent takes can be
reconstructed from the access decisions, the outcomes and the event stream
together.** Where emission is only best-effort, that is weaker, and I treat
the gap as a defect. The hope is to answer "what touched this, when, through
whom?" with a query instead of a shrug. Reach I can't account for isn't
capability, it's exposure.

---

## The front door: one gateway, every client, every tool checked

The reframe named four questions and I've answered two. The fourth, *what sits
in front, enforcing identity and policy*, is the one the [trust
plane](03-the-trust-plane.md) essay is entirely about, but it has a specifically
*tool-plane* shape worth drawing out here, because two things about it only
become obvious once you treat the capability surface as a plane. (In later
notes I call this gateway the agent corridor. The name changed, the job did
not.)

The first: **an agent doesn't reach its tools one way.** A workspace session, a
voice relay, a chat bridge, a remote peer: different clients, the *same* tools
behind them. So the enforcement cannot live in a client. If the identity check
and the per-call authorization sit inside one entry path, every other path
reaches the same tools with no check at all. The front door has to be the *one
gateway every client funnels through*, deciding per call whether *this* identity
may use *this* tool, not the weak question "is the caller known" but the real
one, "is this capability granted to this principal," answered by relationship the
way the [identity essay](11-identity-and-secrets.md) argues. One door, so there is one place the answer is decided. Whether any side door
still skips it is something I have not fully checked, and only the two hook
blocks apply on every surface.

The second is the one I didn't see coming, and it changed how I think about
exposing a plane to anyone outside it. **The catalogue is attack surface, not
just a menu.** I once pointed an external party at a gateway with every dangerous
tool firmly *denied*, and felt safe, and it learned my internal topology
anyway. Because denying a tool stops its *execution*, not its *enumeration*: the
"what's available here" call sailed through unfiltered, and a tool's very *name
and description* disclose that the thing behind it exists. A tool an outsider can
list but never call is still a leak: a free map of your internals for anyone who
asks the door what it offers. Which means for an external caller, "expose
everything and deny most of it" is not just risky, it's ineffective; no deny-list,
however tight, un-tells a name already told. The fix is a **narrow front door
that advertises only the handful of tools that caller should even know exist**,
with descriptions authored for *that* audience and checked to name nothing
internal. What an agent, or an outsider, is allowed to *enumerate* is part of
the policy, not a detail beneath it.

---

## Applications expose tools, not only screens

One consequence of treating tools as a plane is easy to miss. An application
built on the platform does not have to be reachable only through a screen. It
can publish its own operations as tools behind the same gateway, with the same
identity check and the same audit, so a person can reach it through an AI
assistant that calls those tools. The screen and the assistant give the same
answer when the two callers hold equivalent permissions and read the same
version of the data. Both read the same source, but that is a condition, not a
guarantee. Each application stays thin:
it owns its own logic and exposes it twice. I develop that idea in [Thin
Applications](15-thin-applications.md).

---

## Rationalise the transport; don't sandwich it

Between the agent and the tool sits a transport. The accreted version is a
*sandwich*: a generic adapter wrapping each tool onto a network protocol,
fronted by something that aggregates them: two layers, each with its own bugs,
multiplied across every tool.

I ran exactly this sandwich and it oscillated under load. The wrapping layer
had a crash-on-disconnect bug and a subprocess-leak bug, both long-known,
neither fixed upstream. With a handful of tools, tolerable. As the count grew,
the failures cascaded: at any moment one tool was restarting, so the agent
could never get a stable list of what it could do. The plane had become *the*
source of unreliability. The hands kept going numb.

The lesson wasn't "patch the wrapper", patching a stale dependency to keep an
architecture you don't believe in is the workaround-as-destination failure
mode. The lesson was **collapse the layers.** A capable front-end can host the
tools directly (owning their subprocess lifecycle and protocol plumbing), so
there's one layer with explicit start/stop/health and proper cleanup. The
tools don't change; the machinery hosting them does. And the migration mattered
as much as the destination: **one tool per change-window, snapshot first,
observe, then the next.** "Migrate everything at once" is precisely how the
cascade started. Changes to the tool plane deserve the same caution as changes
to any other infrastructure, because that's what they are.

---

## Sessions must outlive the plane

Here's a failure I didn't see coming until it bit me. An agent session, at
startup, learns the tool surface *once*: it connects, lists what's available,
caches the connection, and never re-establishes it. Efficient, right up until
the plane underneath restarts or a credential expires. Then the session is
wedged: holding a handle to a thing that no longer exists, with no in-process
recovery. A live conversation dies because of a blip three layers down.

The cure is a thin **resilience shim** between every session and the gateway
(the moral equivalent of a connection pooler). It presents a stable local face
to the session (which never sees the churn) while holding the durable,
self-healing connection to the plane: refreshing credentials before they
expire, re-establishing a dropped session transparently, pooling upstream
connections so one slow call doesn't block the rest. Crucially it's **thin and
removable**: it relays and heals, nothing more, carrying no policy (that lives
in the gateway). Delete it, point sessions straight at the gateway, and the
only thing you lose is the resilience.

Two hard-won details. First, **error classification must be structural, not
textual.** My first version decided "the session is lost" by substring-
matching the error text, and broke when a perfectly good tool *result*
contained the same phrase, triggering a reconnect storm against itself.
Classify on the structure of the response, never on what a string happens to
say. Second, **a stale-but-present capability list beats a fresh-but-absent
one.** Because sessions list tools exactly once, a cached last-known-good
surface means a slow or down plane can never strand a session toolless.
Degraded is recoverable; empty is not.

---

## A fabric for the long, stateful interactions

Most tool calls are transactional: ask, get an answer, done. But the most
interesting agent work isn't. It's a *long-running, stateful, interactive
session* that survives across many turns, holding context and picking up hours
later. A request/response model can't hold that; the state has to live
*somewhere durable*, outside any single call. I think of this as a **session
fabric**: a managed layer that owns long-lived sessions as first-class durable
objects (stable identity, recoverable transcript, known lifecycle) rather
than ephemeral calls. It and the transactional tool plane are siblings: one
for discrete actions, one for sustained interactions, both first-class
infrastructure, both audited onto the same event stream.

Two principles I'd carry into any version. **Read the durable artifact, don't
scrape the surface**: a long session writes a structured transcript; read
*that* for state and telemetry, never screen-scrape a UI built for human eyes.
And **make it engine-neutral from day one**: define the session contract as
an interface and a normalized event model, so the engine behind a session is
an adapter, not an assumption baked through the stack. The medium will change
underneath you; the fabric shouldn't have to.

---

## What I'm learning in the lab

A few honest things, from building this rather than theorising about it:

- **The capability layer was the real engineering, and I underrated it.** I
  spent my attention on the model and treated tools as plumbing. The plumbing
  was where reliability, safety, and audit actually lived. The model was the
  easy part.
- **"No event" felt fine until I needed the event.** Silent writes cost
  nothing the day you make them and everything the day something breaks and
  you reach for a trace that isn't there. I now treat a write tool that
  doesn't emit as unfinished, though outside the wrapper only my own review
  enforces that.
- **The plane's own failures are the ones that surprise you.** My most
  embarrassing outages weren't the agent doing something wrong. They were the
  plane underneath restarting, expiring, or oscillating, and taking live work
  down. Durability there is not optional polish; and string-matching its
  errors will betray you. Classify failures structurally, never trust the
  text of a message to mean what it says.
- **A stateful backend behind a shared gateway can fail silently, at scale, for
  a very long time.** My worst one: a redeploy left every connected client
  pointed at a session id that no longer existed, so the gateway quietly dropped
  that backend's tools from the surface and skipped them at a warn level that
  *looked like nothing*. Long runs of consecutive failures, no alarm, because a
  skip isn't an error and nobody was watching for the *absence* of a capability.
  Restarting the gateway wouldn't have fixed it; the stale id lived in each
  client's token, not the gateway's memory. The narrow fix was to make tool-only
  backends *stateless* so a redeploy costs nothing. The general lesson is darker:
  the failures that run longest are the ones that look like silence, and a plane
  that can't alarm on *a capability going quiet* can't see them at all.

There is a curated public snapshot of some of the tool-server code. It shows
the typed contracts and the input validation, not a deployment. A six-run pilot hid
an instruction in a tool's output and no session followed it, but that tests the
model and not the gateway ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)). There is no adversarial test of the gateway
itself and no comparison with a simpler baseline.

---

## Where this goes

My working belief is that an agent is only as safe as the surface it acts
through, and that this surface is infrastructure. I have not proven that. What
I can build is a plane where the critical tools are ones I own, every write
is meant to leave a record, sessions survive the plane's bad day, and one
gateway decides which identity may call which tool.

The next piece of work is closing the emission gap: moving the remaining write
tools behind the wrapper so that the rule becomes a mechanism. After that I
want an alarm for a capability going quiet, since that is the failure that ran
longest. I don't know how far this has to go to carry full autonomy, and I
will find out by running it and watching it fail.
