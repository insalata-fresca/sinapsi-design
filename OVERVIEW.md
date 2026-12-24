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

The thesis, learned the expensive way: on the tasks in my lab, **most of my
effort went into the substrate under the model, not the model.** That is a
report of where I spent my time, not a claim that the model is solved. Model
and context failures are real, and the structure described here exists because
of them. Agents are already good at writing the diff, and they are getting
better on a curve I don't control and don't need to. What separates a system
you can trust with production from a clever demo is everything the demo doesn't
film: the substrate underneath the agent that makes trusting it *rational*
rather than hopeful. I read agentic delivery as a governance and systems
problem as much as a modelling one.

---

## The shape of the problem: three separate properties

I keep three properties apart, not one.

**Autonomy** is how much the agent decides and does without a human in the
loop, from suggesting a diff, to merging, to deploying and healing on its own.
**Reach** is what an action can touch, and **accountability** is how completely
it is attributable, reviewable and reversible. They are separate things: an
agent can draft unattended with little reach, and a carefully reviewed action
can still have a large blast radius. *Reach you can't account for isn't
capability, it's exposure.* What decides the controls an action needs is its
effect, not the stage it sits at.

| Action | Autonomy | Reach | What makes it accountable |
|---|---|---|---|
| An agent reads a private document unattended | High | Small, but a read can disclose what it contains | Enforced by the gateway: an identity not granted the tool cannot call it; known secret paths are denied |
| An agent opens a pull request | High | Reviewable diff, but opening it can trigger builds, previews and notifications | A written rule: code lands through a reviewed pull request |
| A merge after an independent review | Medium | The main line and anything downstream that acts on a merge | A written rule: the session that built a change does not merge it |
| A deploy with a tested rollback | High | Production, reversible under stated conditions | A written rule (blast-radius grading), not in code beyond a short list of commands that wait for my approval |
| A deploy without a tested rollback | High | Production, effects not cheaply put back | The same: beyond that short list, nothing stops it for lacking a rollback |
| Destroying a protected machine | Could be attempted unattended | Large, hard to undo | A hook blocks the routes it knows and passes other routes to the same damage |

The table shows what a single line from low to high would hide: the two deploys are the same
action with opposite risk, and the controls differ in kind, from a hook that
blocks to a rule nothing enforces. The stage number alone does not tell you the
risk. The keystone essay is **[the manifesto](00-agentic-delivery-manifesto.md)**.

## The path: stages, and the one inflection that matters

Autonomy is granted in **stages**: the agent reads and drafts, then
opens a pull request, then merges to the main line, then **deploys**, then
operates a fleet. Up to the deploy the surface is usually reversible, because
git gives you undo for free, though a read can disclose and a pull request can
trigger automation. The deploy is usually the inflection: **effects stop being
reversible by default.** Before it, the worst case is "revert and apologise."
After it, a bad action may already have charged a customer or dropped a table.
The stage is a proxy for the effect, and a deploy with a tested rollback can
behave like a merge. So there is no single governance model for the whole
journey. What keeps you safe where effects are reversible is the wrong thing
where they are not.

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
they ask a person. **Red** actions are never autonomous, in any mode. The
grading is by what the call can undo, not by class of tool. How much of it
binds is stated under *What is enforced today* below: the green and yellow
grading is a judgement I wrote down, not a mechanism.

---

## The map: four blocks

The substrate is not a list of features. I find it easiest to hold as four
blocks, and the essay that frames them is
**[Four Blocks](14-four-blocks.md)**.

**The Factory** is the dev factory: agent sessions that know the rules and do
the work, in roles (orchestrator, designer, builder, reviewer, operator).
People build *through* it: a person sets a goal and approves the plan, and the
work runs as bounded missions with a complete context bundle. The session that
builds a change never merges it, which is a rule I keep, not one code
enforces. See
**[Missions, Not Chats](09-missions-not-chats.md)**, plus
**[The Council](07-the-council.md)** for judgement that needs more than one
model, **[Journey-First Design](05-journey-first-design.md)** and
**[Deterministic UI](06-deterministic-ui.md)** for what the Factory renders,
and **[Proving You Didn't Break It](04-proving-equivalence.md)** for
migrations.

**The platform of services** is the shared services the rest depends on:
identity, secrets, certificates, a git forge, deploys, audit, monitoring, an
event bus. Two sites run the same playbooks, with a repair path for the day the
platform itself is down. My transfer hypothesis, which I have not tested, is
that a larger organisation would need the same responsibilities to recur. The
limits sit right next to it: one operator, no tenant isolation, no cost model.
Reproducibility is the precondition for letting an agent anywhere near it: **[One Stack, Reproduced](08-the-self-coded-stack.md)** and
**[Identity and Secrets](11-identity-and-secrets.md)**.

**Applications** are built on platform services, never around them. People
consume them through a screen, or through an AI assistant that calls the
application's tools, and the answer is meant to be the same either way. See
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
is meant to be graduated there by the green, yellow and red classes above; the
first question is enforced today, the second is enforced for what a command
does, and the third only for a short list of commands and the two hook blocks, as
the status section below sets out. A new enforcement layer runs in *shadow*
first, on a clock, before it blocks. The corridor is the subject of
**[The Trust Plane](03-the-trust-plane.md)** (the gateway and its three
questions, and why the agent never holds raw power). The tool plane of
**[The Tool Plane](10-the-tool-plane.md)** is wider: the tool adapters, their
contracts and their lifecycle, with the corridor as the way a call reaches
them. The older "plane" names stay as titles. Seeing every decision is a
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
versioned contracts, and history would land later than live state, with the
lag still a target to set. It is argued,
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
evidence. The record refuses a second answer. Single use of an approval is
enforced for a short list of gateway commands, and I have not verified it
everywhere. *Work* shows missions with an owner, a status and the change that
did them. *Map* shows how the parts connect and follows a merge within about a
minute. People and agents hold separate identities and credentials and pass the
same gateway to the same services. A same-answer check compares what the
cockpit shows with what an agent receives; it runs on demand, on the questions
it has been wired for, and has so far reported a match. It is an application
like any other, built on the platform, and it is the subject of **[The Control Room](19-the-control-room.md)**. What running all of
it taught me is in **[Field Lessons](20-field-lessons.md)**.

---

## Two boundaries and a measurement

I can give a program enough access to read a document without giving it
the right to correct the original. I find it harder to do the same for a
piece of knowledge. If a program guesses who spoke and I save the guess,
it can come back as evidence the next time I ask. I ran into much the same
difficulty trying to say what a shorter CI run told me about a language.

- **[The Private Memory Plane](21-the-private-memory-plane.md)**. Why I keep a name suggested by a recording out of the graph until I have listened.
- **[The Personal Data Vault](22-personal-data-vault.md)**. What I gave up to recover one document with a copy command.
- **[Go and C# After Delivery](23-go-and-csharp-after-delivery.md)**. How I managed to reverse a comparison by changing which tasks I counted.

The December 2026 site notes cover [private memory](https://sinapsi.insalata-fresca.ch/cervello.html),
[personal files](https://sinapsi.insalata-fresca.ch/personal-data.html),
[Go and C#](https://sinapsi.insalata-fresca.ch/go-vs-csharp.html) and
[the field audit](https://sinapsi.insalata-fresca.ch/canon-field-audit.html).

---

## What is enforced today

**Enforced by code.** The gateway decides which identity may call which tool,
and an identity that is not granted a tool cannot call it. Since 18 December
2026 it also checks what a command does (read, write or secret), and a refused
command does not run. Known secret paths are denied, by a heuristic. Since 22
December 2026 a short list of commands waits for my approval, which covers the
exact text, expires, and lets each command run at most once. The approval service
changed on 23 December, and as of 24 December the new one had not run a listed
command yet. Hooks block forcing an overwrite of a credential and
destroying a protected machine, which is the mechanised part of the red floor.

**Observe only.** Beyond that short list, the layer that decides whether a
person must be asked records what it would have decided and blocks nothing. The
review date of a shadow layer once passed without a decision.

**Honour system.** The green and yellow grading is a judgement I wrote down,
and so is the rest of the red floor. Emitting an event after a change is
checked only where a wrapper does it. That code lands through a reviewed pull
request, that the session that built a change does not merge it, and that a
person approves changes to the rules are rules, not mechanisms; nothing binds
an approval to the exact revision that merges. I am the only human operator,
so "independent" always means a different session or model.

**Not measured or tested:** one mission record is published, with timings and
rework but no cost. Two hooks pass their fixtures and are narrower than the
rules they serve. A six-run prompt-injection pilot found no session that
followed a planted instruction, which tests the model and not the gateway.
There is still no comparison against a simpler baseline and no adversarial test
of the gateway itself ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)).

---

## The operating discipline: three rules

Matching accountability to autonomy takes a discipline I state as three rules.

**Governance is always on, but tailored to the stage.** Early steps should be
human-gated, because volume is low and human judgement is the cheapest reliable
check. Later ones *cannot* be: an agent operating a fleet generates more
decisions per minute than any human can meaningfully approve, and a
rubber-stamping human is worse than none. So governance migrates from human
judgement to system-enforced invariants, as far as I have built them. The
gate doesn't disappear, it changes substrate.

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
don't know how far that goes. I have not yet measured it the way it needs
measuring: what I still owe is a comparison against a simpler baseline, cost figures and
an adversarial test of the gateway, and honest labels on what runs and what is still a design.

---

*These essays are deliberately de-positioned: a personal engineering lab and a
way of thinking, not a product or anyone's roadmap. They contain no employer or
client material. Examples are invented or generalised from my own lab, and none
identifies a real system.*

I have prepared code snapshots for [sinapsi-mcp](https://github.com/insalata-fresca/sinapsi-mcp),
[sinapsi-knowledge](https://github.com/insalata-fresca/sinapsi-knowledge),
[sinapsi-factory](https://github.com/insalata-fresca/sinapsi-factory),
[sinapsi-live](https://github.com/insalata-fresca/sinapsi-live),
[sinapsi-sshgw](https://github.com/insalata-fresca/sinapsi-sshgw),
[cervello](https://github.com/insalata-fresca/cervello) and
[personal-documents](https://github.com/insalata-fresca/personal-documents).
You can read the contracts and see how a reader handles a file. The code
alone cannot tell you what runs or which controls bind in my lab.

I used AI assistance in drafting essays 21 to 23 and updating the indexes.
