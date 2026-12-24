# Four Blocks: A Map for Running Agents Like a Platform

*An essay from a personal engineering lab: the thinking, not the tooling.*

For a long time the question I asked every morning was "which chat?" Which
conversation holds the context, which window did I leave the half-finished
change in, which session knows about the decision from last week. It is a
natural question when an agent is something you talk to. It stops being useful
the day agents start doing real work in my infrastructure, because a chat is a
place where talk happens, and the work has other places it needs to live.

This essay is about the question that replaced it. I now ask "which block?":
who builds, what serves, what plugs in, and what rules all of it. There are
four answers, and I keep them on one page. The map is small. Most of its value
is that every tool, every session and every document in my lab can point at it
and mean the same thing. Like everything from the lab, it is opinionated and
provisional, and some of it has only been tested at the scale of one person.

---

## Why a map at all

Before I drew the map I had a pile of parts. A gateway for agent calls. A set
of rules. A service that remembers lessons. A browser cockpit. A pipeline.
Each part was fine. The trouble was that each one described the system from
where it stood. The gateway called itself the centre. The rules document
called itself the floor. The cockpit called itself the interface. A new agent
session reading all three came away with three different pictures and no way
to tell which one was right.

That is the cost of having no map: every tool describes the system
differently, and the differences are never flagged, because each description
is locally true. You only find out when two of them disagree about where a
responsibility lives. In my case the disagreement was usually about who was
allowed to change something, which is the worst thing to be vague about.

A map fixes this by being boring and shared. It does not have to be deep. It
has to be the one picture that a person, an agent and a document can all be
checked against. If a piece of the lab cannot be placed on it, either the
piece is badly designed or the map is wrong, and both are worth knowing.

---

## The four blocks

Here is the map, in the order I think about it.

**The Factory** is where agent sessions that know the rules do the work. It has
roles: an orchestrator that plans and verifies, a designer, a builder, a
reviewer and an operator. People build through it. A person sets a goal and
approves the plan, and the Factory turns that into bounded missions, each with
a context bundle, as I described in [Missions, Not
Chats](09-missions-not-chats.md). One rule keeps the whole block honest: the
session that builds a change never merges it. An independent session reviews
it and the orchestrating session merges it. "Independent" means a different
session or model, because there is one human operator and no second
accountable person. That separation is a rule I follow. It is not a lock, and
nothing mechanical checks it.

**The platform of services** is what the lab runs on. Identity, secrets,
certificates, a git forge, deploys, audit, monitoring and an event bus. This
is my stand-in for what an enterprise shares: the unglamorous services that any
organisation ends up needing. Two sites run the same playbooks, and there is a
repair path for the day the platform itself is down, a degraded mode that
reaches the broken thing without pretending the normal path still works.

**Applications** are what people use. They are built on platform services and
never around them. A person consumes an application through a screen, or
through an AI assistant that calls the application's tools. People and agents
hold separate identities and credentials, and both pass the same gateway.
Under equivalent permissions and the same data version the answer should be
the same either way, a property I come back to in [Thin
Applications](15-thin-applications.md).

**Governance as code** is the fourth block, and it sits across the other three.
It holds the map of what exists, the rules, and the sanctioned procedures, all
as typed records in git. It rules the platform, it rules the applications and
it rules the Factory. Every rule in it says how it is enforced, and the honest
answer is often that nothing enforces it. That gets its own essay in [Honest Labels](18-honest-labels.md).

Four is not a magic number. With three, a rule or a service ended up
homeless. With six, two blocks described the same thing from different angles.

---

## The build path and the consume path

The most useful thing the map does is separate two paths that I used to blur
together.

The **build path** is how something comes into being or changes. A person has
a goal. The Factory plans, builds, reviews and proposes. A merge lands the
change in git. The platform deploys it. The build path is slow on purpose,
because it is where judgement is applied, and it ends in a record.

The **consume path** is how a person uses what exists. They open a screen, or
they ask an assistant, and an application answers using platform services. The
consume path is fast and should feel like nothing. It must not contain a
decision that the build path was supposed to make.

When I mix them, bad things follow. An assistant that edits configuration
while answering a question has smuggled a build into a consume. A screen that
caches a rule instead of reading it has smuggled governance into an
application. Most of the near misses in my lab have been one path leaking into
the other, and having two names for them makes the leak easier to see.

People are on both paths, in different roles. The same person who approves a
plan on Monday asks an application a question on Tuesday. What differs is
which block they touch, and therefore which rules apply.

---

## The three seams of the Factory

The Factory is the block people build through, so it is the one with the most
contact with the others. It touches each of them at one place, and I call
those places seams.

The first seam is into governance, and it runs in one direction with a twist.
The Factory reads governance: the rules it must follow, the map of what
exists, the procedures it is meant to use. It may also propose changes to
governance, as a reviewed change like any other.

The sequence for a change to the rules is this. A person approves it. For
ordinary code, an independent session reviews the change and the orchestrating
session merges it. Merging is not approval, and I try not to let the text
imply it is. The person's approval of a rule change rests on the honour system
and an audit record. Nothing yet binds that approval to the exact revision
that ends up merged, so a reviewing session and a merging session could, in
principle, change the rules they work under. What stands against that today is
the rule and the record. A stronger gate would bind the person's approval to a
specific revision, and refuse any merge of a different one. I have not built
it. So I do not claim that the Factory cannot rewrite its own constraints. It
is a rule, not a lock.

The second seam is into the platform. The Factory operates the platform, but
only through the agent corridor, the single gateway every agent call passes
through. It does not reach around it, even when reaching around would be
faster. This is the seam where the rules about blast radius apply: a
reversible action proceeds and is audited, a stateful or wide one asks a
person, and some are never autonomous. Only part of that is enforced. The
gateway enforces which identity may call which tool and checks what a command
does, a short list of commands waits for my approval, and hooks block two
things everywhere. Beyond that, the grading by blast radius is a judgement
written down.
I wrote the long form of this in [The
Trust Plane](03-the-trust-plane.md), and the corridor is simply that idea with
a plainer name.

The third seam is into applications. The Factory designs and builds them. It
starts from the person who will use the thing and the journey they are on, then
derives the screen, then builds it on platform services. Here the Factory is a
tool maker and the application is the product of its work. Once the
application exists it belongs to the consume path and the Factory steps back.

Three seams, three different verbs: reads and proposes, operates, designs and
builds. I find it helpful that the verbs differ, because each one implies a
different kind of check. Proposing implies review. Operating implies the
corridor. Building implies a reviewer who is not the builder.

---

## What lives inside the platform

Three things inside the platform are large enough to deserve their own place on
the map. I give each a short passage here, and a longer one elsewhere.

**The agent corridor.** One gateway for every agent call, asking three
questions. May this identity call this tool? What does this call actually do,
whether it reads, writes or touches a secret, as typed where the tool lives?
Must a person be asked? Autonomy is graduated by blast radius, and a new
enforcement layer runs in shadow first, on a clock, before it is allowed to
block anything. The earlier essays call this the trust plane or the tool plane.
Those names stay as titles, and the thing is now just the corridor.
Of the three questions, the first two are enforced by code today, the second for
what a command does, and the two hooks also bind. The third is enforced only for
a short list of commands that wait for my approval. Beyond that list, the layer
that decides whether a person must be asked is in
shadow: it records what it would have decided and blocks nothing. The detail
is in [The Trust Plane](03-the-trust-plane.md).

**The data platform.** This one is a design study, and I want that said
plainly: it does not run in my lab. It is built around the Data Spine, a
streaming and event-driven core with data contracts, where each data domain
publishes its cleaned data once and others read it. The idea is "publish once,
keep it current, serve it." I think the design is sound, and I have not proven
it. The essay is [The Data Spine](16-the-data-spine.md), and it is explicit
about what is untested.

**The knowledge service.** One service with many domains: governance, learned
lessons, reference material, personal data scoped by identity, and a domain for
what each piece of data means. The important rule is that governance is the
only binding domain. Governance is knowledge that has been ratified; the other
domains inform and do not bind. Sessions are grounded from this service rather
than from their own memory, and grounded again after their context is
compacted. See [The Knowledge Service](17-the-knowledge-service.md).

Notice how the fourth block and the knowledge service meet. Governance as code
is the block that rules everything. The knowledge service is where governance
is stored and served, as its one binding domain. So the block that rules the
other three is itself the binding part of a service inside the platform. That
loop raises a question I have to keep separate from the tidy picture, because
three different things can be called "the rules".

The first is the canonical revision, the one in git. The second is the index a
session reads for grounding, which is a copy and can lag. The third is the
version a gate actually uses when it decides. They should be the same revision.
Whether they are is a fact to check, not one to assume. As design intent, and
not as something I can say is built, a session that cannot confirm the rules it
holds are current should refuse to act on them. On a mismatch or an outage the
repair path should lean on the one human operator, never on the component being
repaired. A broken rule service cannot be trusted to fix its own rules.

The open question is plain. Can the system load, change and recover its own
rules without trusting the component it is trying to control? I do not know
yet. Enforcement does sit elsewhere: in the corridor, in hooks, in review
gates. That helps, but it does not answer the question.

---

## A transfer hypothesis, not a claim

I did not design the lab to model a company. The problems rhyme at a smaller
size, so I wonder whether the map transfers. I hold that as a hypothesis.

Read across, my handful of services for identity, secrets, certificates and
deploys looks like the shared services of a larger organisation. The corridor
looks like the gateway and policy layer platform teams build. The Factory looks
like a delivery capability. Governance as code looks like what compliance and
architecture functions try to be: rules written down, typed, versioned, and
stating how they are enforced.

The limits sit right beside it. There is one operator, who is also the
platform team, the compliance function and the user. There is no tenant
isolation. There is no cost model. There is no baseline comparison against a
simpler setup, so I cannot say the map beats a plain pipeline with good
discipline. The roles are real in the map and fictional in the staffing.

Nor is the map new. Most of its parts are familiar: a pipeline, shared
services, a gateway, policy in git. The question it tries to answer is a
narrower one. How much authority should I give an actor that is unreliable,
how do I verify the grant, and how do I take it back?

---

## What I'm learning in the lab

The map has not been tested against scale, and I would be misleading you if I
implied otherwise.

One mission record is published, with timings and rework but no cost
([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)). There is no adversarial test of the gateway itself, and a six-run
injection pilot tests the model, not the gateway.

A one-person lab cannot prove multi-tenant load. I have never had two teams
contend for the same corridor, or a noisy neighbour. I have exercised the
corridor with a few identities. Whether it holds when they are numerous and
adversarial is open.

It cannot prove a cost model or a gain over a simpler baseline. I know roughly what the lab costs me to run. I
do not know what a block costs per team or per month where somebody has to
justify the number.

It cannot prove organisational change. The hardest part of the four-block idea
in a real company is not technical. It is getting a delivery team, a platform
team and a governance function to agree that rules live in git and are owned
like code. I have not had to persuade anyone. I am wary of any claim, mine
included, that treats that as a detail.

Some pieces are also not mature in the lab itself. The data platform is a
design study. The meaning domain of the knowledge service, the layer that
records what each piece of data means, is not proven. Part of the corridor's
newer enforcement is still in shadow, and the map does not turn a shadow
layer into a blocking one. A map is a claim about structure. It makes no claim
that every box is finished.

A map can also go stale like any document. I am not sure something complains
everywhere when the lab changes and the map does not. The cockpit in [The Control Room](19-the-control-room.md) is one place I try
to keep the map honest, by showing how the parts connect.

---

## Where this goes

The next step is to keep using the map until it breaks. I place every new
piece on it before I build the piece, and I record the cases where a piece will
not fit. Those cases are the useful ones. They either show me a missing block,
which I doubt, or a piece that was doing two jobs and should be split.

Past that I want to find out how much of the map survives contact with someone
else's setting. The way to learn that is to hand the four names to a person
who runs a real platform and watch where they object. Their objections will
tell me which blocks are universal and which are habits of my own lab.

The deeper test is whether the question has really changed. If I am still
asking "which chat?" in six months, the map was decoration. If I ask "which
block?" and the answer tells me who builds, what serves, what plugs in and what
rules it, then the question was worth replacing. The rest of these essays
take the blocks one at a time: the [Data Spine](16-the-data-spine.md), the
[Knowledge Service](17-the-knowledge-service.md), and the [Honest
Labels](18-honest-labels.md) that keep the rules truthful.
