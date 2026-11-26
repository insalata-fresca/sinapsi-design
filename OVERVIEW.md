# What It Takes to Let an Agent Ship, and Not Regret It

*An overview from a personal engineering lab: the whole argument in one read.
The essays go deeper.*

If you arrived from the diagram-led site at
[sinapsi.insalata-fresca.ch](https://sinapsi.insalata-fresca.ch), this is the
summary of the thinking behind it. The essays in this repository are the last
stop: the site shows how the parts connect, and each essay argues one part in
full.

They circle one question, worked out by hand rather than asserted: **what has
to be true before you can let an AI agent build and operate real software, and
not regret it?** It is a lab, not a product, a company or a roadmap. The essays
are where I have landed so far.

The one-sentence thesis, learned the expensive way: **the model was never the
hard part.** Agents are already good at writing the diff, and they are getting
better on a curve I don't control and don't need to. What separates a system
you can trust with production from a clever demo is everything the demo doesn't
film: the substrate underneath the agent that makes trusting it *rational*
rather than hopeful. Agentic delivery is a governance and systems problem
wearing an AI costume.

---

## The shape of the problem: two axes

I model an agentic system on two axes, not one.

**Autonomy** is how much the agent decides and does without a human in the
loop, from suggesting a diff, to merging, to deploying and healing on its own.
**Reach and accountability** is how far its actions extend into systems that
matter, bound to how completely each action is attributable, reviewable and
reversible. I tie them into a single axis on purpose: *reach you can't account
for isn't capability, it's exposure.*

```
 autonomy
   ^
   |   (C) lose control          (D) the viable
   |   high autonomy,                 frontier
   |   thin accountability       autonomy and
   |   fast, breaks the          accountability
   |   things you can't see      climb together
   |
   |   (A) safe but inert        (B) over-governed
   |   glorified autocomplete    heavy review, little
   |                             autonomy: stalls
   +-------------------------------------------> reach & accountability
```

Three of the four corners are failure modes. The popular, dangerous one is
**(C)**: an agent with production credentials and no reversible surface
beneath it. The only durable place is **(D)**, on the diagonal. Because the
blast radius compounds faster than the autonomy that caused it, staying there
means building accountability *ahead* of autonomy, not after. The keystone
essay is **[the manifesto](00-agentic-delivery-manifesto.md)**.

## The path: stages, and the one inflection that matters

Climbing the diagonal happens in **stages**: the agent reads and drafts, then
opens a pull request, then merges to the main line, then **deploys**, then
operates a fleet. Everything up to the deploy is reversible, because git gives
you undo for free. The deploy is the inflection: **irreversibility enters the
system.** Before it, the worst case is "revert and apologise." After it, a bad
action may already have charged a customer or dropped a table. So there is no
single governance model for the whole journey. What keeps you safe before the
first deploy is the wrong thing after it.

## The principle I'd keep if I threw the rest away

The first reflex is **per-command gating**: intercept every action and ask a
person "allow this?" It feels rigorous, and it thinks about the problem one
layer too low.

**Control is not the sum of permission prompts. Control is reversibility plus
review plus scope.** Can the effect be undone, and how cheaply? Is the unit of
change legible before it bites, because **accountability lives at the diff, not
at the keystroke**? Is the action inside the bounds the agent was granted? So:
**gate the irreversible and the out-of-scope; let the reversible and in-scope
flow.** A thousand edits inside a branch need no prompts. The one `DROP TABLE`
against production needs a wall.

Per-command gating spends the human's attention, the scarcest resource in the
system. A person who approves four hundred harmless writes approves the
four-hundred-and-first without reading it, and that one was the `DROP TABLE`.

> Grant capability only on a reversible surface, under review. Gate only what
> is irreversible or out of scope. Spend human attention like it's the thing
> you're protecting, because it is.

In practice I grade this by blast radius. **Green** actions are reversible in
place: they proceed and are audited. **Yellow** actions are stateful or wide:
they ask a person. **Red** actions are never autonomous, in any mode. Nothing
gates by class of tool, only by what the call can undo. The corridor below is
where that grading is applied.

---

## The map: four blocks

The substrate is not a list of features. I find it easiest to hold as four
blocks, and the essay that frames them is
**[Four Blocks](14-four-blocks.md)**.

**The Factory** is the dev factory: agent sessions that know the rules and do
the work, in roles (orchestrator, designer, builder, reviewer, operator).
People build *through* it: a person sets a goal and approves the plan, and the
work runs as bounded missions with a complete context bundle. The session that
builds a change never merges it. See
**[Missions, Not Chats](09-missions-not-chats.md)**, plus
**[The Council](07-the-council.md)** for judgement that needs more than one
model, **[Journey-First Design](05-journey-first-design.md)** and
**[Deterministic UI](06-deterministic-ui.md)** for what the Factory renders,
and **[Proving You Didn't Break It](04-proving-equivalence.md)** for
migrations.

**The platform of services** is the enterprise at scale: identity, secrets,
certificates, a git forge, deploys, audit, monitoring, an event bus. Two sites
run the same playbooks, with a repair path for the day the platform itself is
down. Reproducibility is the precondition for letting an agent anywhere near
it: **[One Stack, Reproduced](08-the-self-coded-stack.md)** and
**[Identity and Secrets](11-identity-and-secrets.md)**.

**Applications** are built on platform services, never around them. People
consume them through a screen, or through an AI assistant that calls the
application's tools, and the answer is the same either way. See
**[Thin Applications](15-thin-applications.md)**.

**Governance as code** is the map of what exists, the rules, and the sanctioned
procedures, as typed records in git. It rules the platform, the applications
and the Factory. Every rule states how it is enforced, which is the subject of
**[Honest Labels](18-honest-labels.md)**, and the documents that describe the
system are derived from what it did, not written from memory:
**[Documentation That Cannot Lie](01-documentation-that-cannot-lie.md)**.

## Inside the platform

**The agent corridor.** One gateway for every agent call, asking three
questions: may this identity call this tool; what does this call do (read,
write or secret, typed where the tool lives); must a person be asked. Autonomy
is graduated there by the green, yellow and red classes above. A new
enforcement layer runs in *shadow* first, on a clock, before it blocks. Two
early essays call it the plane: **[The Trust Plane](03-the-trust-plane.md)**
(why the agent never holds raw power) and
**[The Tool Plane](10-the-tool-plane.md)** (tools as infrastructure). The names
stay as titles; the thing itself is the corridor. Seeing every decision is a
separate job, covered in **[The Decision Trail](12-the-decision-trail.md)**,
and governing a judge you don't watch is
**[Continuous Trust](13-continuous-trust.md)**.

**The Data Spine** is a **design study** that does not run in my lab. It is a
streaming, event-driven core with data contracts: each data domain turns its
raw data into a clean form once and owns it, a Streamhouse inside the spine
keeps business state current by key and serves live views, and an analytical
plane stays in sync because streams land in it as tables. It is served four
ways: event streams for applications that must react, SQL and REST for live
views, tools through the corridor for agents, and queries at scale for
analytics. The motto is *publish once, keep it current, serve it.* The prices
are stated in the essay: exactly-once costs latency, and at-least-once needs
idempotent upserts. Hot paths may keep a local cache, shared views need
versioned contracts, and history lands in minutes, not seconds. It is argued,
not proven: **[The Data Spine](16-the-data-spine.md)**.

**The knowledge service** is one service with many domains: governance,
learned (lessons, caveats, past decisions), reference (documents and books),
personal (private data, scoped by identity) and meaning (what each piece of
data means). Governance is the one *binding* domain: it is knowledge that has
been ratified. The others inform. A domain changes by capture (informing) or by
ratification (a reviewed change a person approves). Sessions are grounded from
the service rather than from their own memory, and again after their context is
compacted. That is **[Grounding the Agent](02-grounding-the-agent.md)** and
**[The Knowledge Service](17-the-knowledge-service.md)**. The meaning domain is
the part I have not yet proven.

## One application on the platform: the control room

**The control room** is one cockpit for a person, phone first. *Now* is a
decision inbox: what an agent cannot decide alone lands as a card with the
evidence, answered once and applied once. *Work* shows missions with an owner,
a status and the change that did them. *Map* shows how the parts connect and
follows a merge within about a minute. Agents ask through the same door, and a
same-answer check compares what the cockpit shows with what an agent receives.
It is an application like any other, built on the platform, and it is the
subject of **[The Control Room](19-the-control-room.md)**. What running all of
it taught me is in **[Field Lessons](20-field-lessons.md)**.

---

## The operating discipline: three rules

Holding all of it on the diagonal takes a discipline I state as three rules.

**Governance is always on, but tailored to the stage.** Early steps should be
human-gated, because volume is low and human judgement is the cheapest reliable
check. Later ones *cannot* be: an agent operating a fleet generates more
decisions per minute than any human can meaningfully approve, and a
rubber-stamping human is worse than none. So governance migrates from human
judgement to system-enforced invariants. The gate doesn't disappear, it
changes substrate.

**Progression is earned by evidence, not scheduled by date.** "The agent gets
merge rights in Q3" is a wish wearing a calendar. An agent advances when the
track record (in-scope diffs, a measured false-action rate, clean reversions)
says it has earned it. Maturity is a measurement, not a milestone.

**Capability has to justify its own governance.** Every grant of reach must be
justified by the value it unlocks against the exposure it creates. This rule
keeps the other two honest.

---

## Where this goes

I think agentic delivery will keep turning out to be a governance problem the
whole time it looked like a modelling one. The models will keep getting better
at the diff, and that changes less than people expect. What separates a system
you can trust from a demo is the substrate: reversible surfaces,
legible units of change, bounded scopes, a source of truth the agent stands on,
a corridor its power flows through, and governance that migrates from human to
system as the stakes rise.

The endgame I am working toward is not "the agent does everything." It is a
system where a human sets intent and bounds, then spends attention only on the
few decisions that are genuinely irreversible or out of scope, and trusts the
rest because the rest runs on a surface built to make that trust rational. I
don't know how far that goes. The only way to find out is to build it and
watch, and to keep honest labels on what runs and what is still a design.

---

*These essays are deliberately de-positioned: a personal engineering lab and a
way of thinking, not a product or anyone's roadmap. They contain no employer or
client material. Examples are invented or generalised from my own lab, and none
identifies a real system. There is a reference implementation behind much of
this, at [sinapsi-mcp](https://github.com/insalata-fresca/sinapsi-mcp); it is
in progress and curated, not a mirror of a live system.*
