# What It Takes to Let an Agent Ship — and Not Regret It

*An overview from a personal engineering lab. Start here; the essays go deeper.*

This is the start-here page for a collection of essays from a personal
engineering lab. They circle one question, worked out by hand rather than
asserted: **what has to be true before you can let an AI agent build and
operate real software, and not regret it?** It's a lab — not a product, a
company, or anyone's roadmap. The essays are where I've landed so far; this
page is the whole argument in one read, and a map into each of them.

The one-sentence thesis, learned the expensive way: **the model was never the
hard part.** Agents are already good at writing the diff, and they're getting
better on a curve I don't control and don't need to. What separates a system
you can trust with production from a clever demo is everything the demo doesn't
film — the substrate underneath the agent that makes trusting it *rational*
rather than hopeful. Agentic delivery is a governance and systems problem
wearing an AI costume. Almost all of the engineering is in the costume's
lining.

---

## The shape of the problem: two axes

I model an agentic system on two axes, not one.

**Autonomy** is how much the agent decides and does without a human in the
loop — from suggesting a diff, to merging, to deploying and healing on its own.
**Reach and accountability** is how far its actions extend into systems that
matter, bound inseparably to how completely each action is attributable,
reviewable, and reversible. I tie reach and accountability into a single axis
on purpose: *reach you can't account for isn't capability, it's exposure.*

```
 autonomy
   ^
   |   (C) lose control          (D) the viable
   |   high autonomy,                 frontier
   |   thin accountability       autonomy and
   |   — fast, breaks the        accountability
   |   things you can't see      climb together
   |
   |   (A) safe but inert        (B) over-governed
   |   glorified autocomplete    six approval gates,
   |                             nobody uses it — stalls
   +-------------------------------------------> reach & accountability
```

Three of the four corners are failure modes. The popular, dangerous one is
**(C)**: high autonomy on thin accountability — an agent with production
credentials and no reversible surface beneath it. The only durable place is
**(D)**, on the diagonal, moving both axes up together — and because the
relationship is *non-linear* (a small increase in autonomy demands
disproportionately more accountability, since the blast radius compounds faster
than the autonomy that caused it), staying on the diagonal means building
accountability *ahead* of autonomy, not after. The full argument is the
keystone essay, **[the manifesto](00-agentic-delivery-manifesto.md)**.

---

## The path: stages, and the one inflection that matters

Climbing the diagonal happens in **stages** — discrete steps, each with its own
dominant risk and its own thing-that-must-be-true before you earn the next: the
agent reads and drafts, then opens a pull request, then merges to the main
line, then **deploys**, then operates a fleet. Everything up to the deploy is
reversible — git gives you undo for free. The deploy is the inflection:
**irreversibility enters the system.** Before it, the worst case is "revert and
apologise." After it, a bad action may have already charged a customer, dropped
a table, or paged a region.

That single transition is why I don't believe in one governance model for the
whole journey. The thing that keeps you safe before the first deploy is the
wrong thing after it — and the substrate has to change to match.

---

## The principle I'd keep if I threw the rest away

When people first try to make an agent safe, they reach for **per-command
gating** — intercept every action, ask a human "allow this `rm`? this `write`?
this call?" It feels rigorous. It is the opposite of safety, and the clearest
sign of thinking about the problem one layer too low.

**Control is not the sum of permission prompts. Control is reversibility plus
review plus scope.** Can the effect be undone, and how cheaply? Is the *unit of
change* legible before it bites — because **accountability lives at the diff,
not at the keystroke**? Is the action inside the bounds the agent was granted?
Frame it this way and the strategy inverts: **gate the irreversible and the
out-of-scope; let the reversible and in-scope flow.** A thousand edits inside a
branch need no prompts — the branch is a reversible surface under review. The
one `DROP TABLE` against production needs a wall.

Per-command gating gets this backwards, and the cost has a name: **alert
fatigue.** Gating benign, high-frequency actions doesn't spend the agent's
freedom — it spends *the human's attention*, the scarcest, least renewable
resource in the system. A person who approves four hundred harmless writes
approves the four-hundred-and-first without reading it, and that one was the
`DROP TABLE`. Gating benign actions doesn't raise the human's guard; it grinds
it down.

> Grant capability only on a reversible surface, under review. Gate only what
> is irreversible or out of scope. Spend human attention like it's the thing
> you're protecting — because it is.

---

## What building that substrate actually requires

If trust is going to be rational, the reversible-surface-under-review has to be
*built*, not assumed. That construction is what the rest of the essays are
about — and they're less a list of features than the load-bearing walls of one
structure.

**The agent has to act on what's true, not what it remembers.** In-context
memory is a cache with no invalidation; hand-written docs drift and become
confidently wrong. So I ground every session in a live, queryable source of
truth and inject the right context *before* the agent reasons —
**[Grounding the Agent](02-grounding-the-agent.md)** — and I stop writing
documentation as prose, deriving it instead from an audited record of what
actually happened, so a reader knows, sentence by sentence, which words are
computed and which are merely claimed —
**[Documentation That Cannot Lie](01-documentation-that-cannot-lie.md)**.

**The agent must never hold raw power.** Handing it credentials is the original
sin; instead every action — especially every reach into an *external* system —
routes through an identity-scoped, policy-enforcing, audited plane that grants
the least power that still reaches the goal, so an agent can be trusted with
real access precisely because it structurally cannot exceed it —
**[The Trust Plane](03-the-trust-plane.md)**. Its tools are infrastructure in
their own right, where every write emits an event, a single gateway checks
every tool call for every client, and sessions survive behind a resilient front
door — **[The Tool Plane](10-the-tool-plane.md)** — and a fleet that needs a
human to paste a secret neither scales nor audits, so identity is scoped per
actor, secrets are delivered at runtime, and authorization is decided by
*relationship* rather than static config —
**[Identity and Secrets](11-identity-and-secrets.md)**. And because an agent
that acts on its own is only as trustworthy as your ability to see *why* each
action was allowed, every decision the machinery makes — allow, deny, ask —
becomes a typed, correlated, queryable event, so "why was this permitted?" has
an answer with a rule attached instead of a shrug —
**[The Decision Trail](12-the-decision-trail.md)**. And seeing those decisions is
not the same as governing them: the authority to act on its own is a per-class
trust that has to be *earned by proven reliability, audited by something with no
stake in the verdict, and revocable in a single move* — with the auto-path
sampled for human eyes, the gate red-teamed on purpose, and the human floor held
to a clock — **[Continuous Trust](13-continuous-trust.md)**.

**"Looks the same" is not proof.** For the migrations and refactors that
actually scare me, I run old and new side by side on real input and gate the
cutover on accumulated evidence of behavioural equivalence, never on a date —
**[Proving You Didn't Break It](04-proving-equivalence.md)** — and for anything
the agent renders, I make every surface trace to an authored spec and a shared
canon, then reconcile against it, because freestyle agent UI drifts —
**[Deterministic UI](06-deterministic-ui.md)**. The half of interface work that
decides usability happens before any pixel, in modelling the human's journey —
**[Journey-First Design](05-journey-first-design.md)**.

**Work has structure, judgement has redundancy, and the platform is
reproducible.** Ad-hoc chat doesn't stay safe; I structure work as governed
missions with a complete context bundle, verified on return, where the
orchestrator *governs* but never absorbs the work —
**[Missions, Not Chats](09-missions-not-chats.md)**. A single model is a single
point of failure for judgement, so the calls that warrant the cost get several
independent models, synthesised by weighing rather than majority vote —
**[The Council](07-the-council.md)**. And none of it holds if every service is
a snowflake: reproducibility — one canonical stack, shared conventions as
versioned packages, image-first deploys driven by a release event — is the
precondition for ever letting an agent ship at all —
**[One Stack, Reproduced](08-the-self-coded-stack.md)**.

Read together, these aren't a pile of clever mechanisms. They're answers to the
same question: *what makes the surface under the agent reversible, legible, and
bounded enough that letting go is the rational choice?*

---

## The operating discipline: three rules

Holding all of it on the diagonal takes a discipline I state as three rules.

**Governance is always on, but tailored to the stage.** Early steps should be
human-gated, because volume is low and human judgement is the cheapest reliable
check. Later ones *cannot* be — an agent operating a fleet generates more
decisions per minute than any human can meaningfully approve, and a
rubber-stamping human is worse than none. So governance migrates from human
judgement to system-enforced invariants; the gate doesn't disappear, it changes
substrate.

**Progression is earned by evidence, not scheduled by date.** "The agent gets
merge rights in Q3" is a wish wearing a calendar. An agent advances when the
track record — in-scope diffs, a measured false-action rate, clean reversions —
says it has earned it. *Let the evidence set the pace, not the calendar.*
Maturity is a measurement, not a milestone.

**Capability has to justify its own governance.** Autonomy is not an end. Every
grant of reach must be justified by the value it unlocks against the exposure
it creates; capability that doesn't pay for the controls it requires shouldn't
be granted. This rule keeps the other two honest.

---

## Where this goes

I think the industry is going to spend the next few years discovering, the
expensive way, that agentic delivery is a governance problem the whole time it
looked like a modelling one. The models will keep getting better at the diff;
that changes less than people expect. What separates a system you can trust
from a demo is the part nobody films — the reversible surfaces, the legible
units of change, the bounded scopes, the source of truth the agent stands on,
the planes its power flows through, the governance that migrates from human to
system as the stakes rise.

The endgame I'm working toward isn't "the agent does everything." It's a system
where autonomy and accountability have climbed the diagonal together to the
point that a human sets intent and bounds, then spends their attention only on
the handful of decisions that are genuinely irreversible or genuinely out of
scope — and trusts the rest, because the rest runs on a surface built to make
that trust rational. I don't know how far up the diagonal it goes. I'm fairly
sure the only way to find out is to build it and watch — and to not put it on a
calendar.

---

*These essays are deliberately de-positioned: a personal engineering lab and a
way of thinking, not a product or anyone's roadmap. They contain no employer or
client material and no operational specifics of any real system; every
illustrative example is invented. There's a reference implementation behind much
of this — the MCP servers and shared libraries — that reasons about these ideas
in code you can compile and run; it's in-progress and curated, not a mirror of a
live system.*
