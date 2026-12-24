# How I Think About Agentic Software Delivery

*An essay from a personal engineering lab: the thinking, not the tooling.*

The first time an agent's work touched something I could not cleanly undo, I
realised my entire safety story had been *me watching the screen*. Watching
does not scale. The question I now work on in my lab, with my hands instead of
my opinions, is **what has to be true so I can stop watching, and not regret
it?**

Most of what I read about letting agents write software stops at the demo: an
agent writes a function, opens a pull request, the crowd claps. That's the
easy 20 minutes. The interesting engineering is everything that comes after.

This is how I've come to think about that. It is opinionated and it is
provisional. I change my mind when the lab tells me I'm wrong.

---

## Autonomy, reach and accountability

Three things get blurred together here, and I try to keep them apart.

**Autonomy** is how much the agent decides and does without a human in the
loop. Suggesting a diff is low autonomy. Merging, deploying, and rolling back
on its own is high.

**Reach** is what an action can touch: which systems, which data, how many
people, how far the effect travels once it has happened.

**Accountability** is how completely each action is attributable, reviewable,
and reversible.

They are separate. An agent can draft unattended all day with almost no reach.
A carefully reviewed action can still have a very large blast radius. So I do
not read autonomy off a stage number or off how many approvals sit in front of
an action. I ask what the action can *do*, and which *controls* sit between the
action and that effect.

The trap is treating these as one dial, or as dials that rise together by
themselves. They do not. Reach can be large where autonomy is low, and small
where autonomy is high. And a control only counts if I can say how it applies:
enforced by the gateway or a hook, observed in shadow (it records what it
would decide and blocks nothing), or a written rule that nothing enforces.
Here are six actions, each placed on the three properties separately.

| Action | Autonomy (runs without a person?) | Reach (what it can touch or disclose) | What makes it accountable |
|---|---|---|---|
| An agent reads a private document unattended | High | Small and bounded, but a read can disclose what it contains | Enforced by the gateway: an identity that is not granted the tool cannot call it, and known secret paths are denied. What I grant is a judgement |
| An agent opens a pull request | High | The diff is reviewable, but opening it can trigger builds, previews and notifications | A written rule: code lands through a reviewed pull request. Nothing checks it |
| A merge after an independent review | Medium: a different session or model reviews, and I approve the plan | The main line, other people's work, anything downstream that acts on a merge | A written rule: the session that built a change does not merge it. Nothing enforces it, and there is one human operator |
| A deploy with a tested rollback | High | Production, but reversible under stated conditions: a flag, a rollback I have exercised | The grading by blast radius is a written rule. The gateway checks what a command does, but beyond a short list of commands that wait for my approval the grading is not in code |
| A deploy without a tested rollback | High, the same as above | Production, with effects I cannot cheaply put back | The same: beyond that short list, nothing stops it for lacking a rollback |
| Destroying a protected machine | An agent could attempt it unattended | Large and hard to undo | A hook blocks the routes it knows and passes other routes to the same damage (fixtures: 5 of 5 blocked, 1 of 4 other routes blocked) |

The table shows what a single line from low to high would hide. Autonomy is high in most rows, yet
reach differs, and the controls differ in kind, from a hook that
blocks to a rule I wrote down. The two deploys are the same action with the
same autonomy and opposite risk, which a single line could not draw. So the
stage number alone does not tell you the risk. I ask three things of each
action: how much it decides unattended, what it can touch or disclose, and
which control, of which status, stands in front of it. Accountability has to be
built ahead of autonomy, not after, because the blast radius of an autonomous
mistake grows faster than the autonomy that caused it.

---

## The stages

Autonomy is granted in **stages**, discrete
steps, each with its own character, its own dominant risk, and its own
thing-that-must-be-true before you earn the next one. They are not evenly
spaced; the complexity of each stage grows faster than the one before. The
stage number is a convenient label. What decides how much control a given
action needs is its effect, which the stage only usually predicts.

A sketch of how I stage it:

```
stages, in the order I usually grant them →
                                                      ┌────────────┐
                                                      │  S4: fleet │
                                          ┌───────────┤  operates  │
                                          │ S3: ships │  + heals    │
                              ┌───────────┤ to prod   │            │
                  ┌───────────┤ S2: lands │           │            │
      ┌───────────┤ S1: opens │ to main   │           │            │
      │ S0: reads │ a PR      │ (merged)  │           │            │
      │ + drafts  │           │           │           │            │
      └───────────┴───────────┴═══════════┴───────────┴────────────┘
                              ▲
                    THE INFLECTION (usually here):
                    the first effect that leaves the reversible surface
```

- **S0: comprehension and drafting.** The agent reads the codebase and
  proposes. Nothing it writes is hard to undo. A read is not free of effect,
  though: it can disclose information, so what the agent may read is a
  control of its own. Risk is mostly *wasted human attention*, plus
  disclosure.
- **S1: proposing change.** It opens pull requests. The pull request is the
  most reviewable, most undoable artifact there is, but opening one can also
  trigger automation (builds, previews, notifications). The effect is
  reversible only if I know what that automation does.
- **S2: landing change.** It merges to the main line. Now it affects other
  people's work, but a revert is usually one commit away, unless something
  downstream acts on the merge before anyone reverts it.
- **S3: release.** It deploys to production. **This is where the effects
  change character.**
- **S4: operating.** It runs the fleet: scales, patches, responds to
  incidents, heals. Reach is now continuous and ambient.

The thing I want to mark, because everything in the next two sections hangs
off it, is the **═══ divider at S3**. At the first deploy, effects usually stop
being reversible by default. Before it, the worst case is usually "revert and
apologise." After it, a bad action can have already charged a customer,
dropped a table, sent an email, or paged a region. The undo is no longer free,
and sometimes there is no undo at all.

I place the divider at S3 because that is where it usually falls, not because
the stage number causes it. A deployment can be reversible under stated
conditions: a flag that turns it off, a rollback I have actually exercised, a
change that is idempotent. Then it behaves like S2. A merge that triggers an
unreviewed release behaves like S3. So the test at each stage is the same
two questions: what can this action change that I cannot cheaply put back, and
which control stands between the action and that change?

That is why I don't believe in one governance model for the whole journey.
**What keeps you safe where effects are reversible is the wrong thing where
they are not, and vice versa.**

---

## The three rules of staged governance

Governance, to me, is not a gate you add at the end. It is a property that
is *always present* and *deliberately re-shaped at every stage*. I hold
three rules.

**Rule 1: Governance is always on, but tailored to the stage.** Early stages
should be **human-gated**: a person reviews and approves, because the volume
is low, the stakes per action are bounded, and human judgement is the
cheapest reliable check you have. Later stages **cannot** be human-gated,
because human gating does not scale: an agent operating a fleet generates
more decisions per minute than any human can meaningfully approve, and a
human who rubber-stamps is worse than no human at all (you've added latency
and removed nobody's mistakes). So governance must *migrate* from human
judgement to **system-enforced invariants** as autonomy and reach grow. The
gate doesn't disappear; it changes substrate, from a person to a property
the system is meant to provide by construction, as far as I have built it.

**Rule 2: Progression is earned by evidence, not scheduled by date.** This
is the rule I violate most often and regret most often. The temptation is to
write "agent gets merge rights in Q3." That is a wish wearing a calendar.
The right posture: **let the evidence set the pace, not the calendar**. An
agent advances to the next stage when the *evidence* says it has earned it: a
track record of in-scope diffs, a measured false-action rate, clean
reversions, a maturity of the surrounding controls. Maturity is a
measurement, not a milestone. If the evidence isn't there on your preferred
date, the date was the problem.

**Rule 3: Capability must justify its own governance.** Autonomy is not an
end. Every grant of reach must be justified by the value it unlocks, weighed
against the exposure it creates. "Could the agent do this?" is the wrong
question; "does the value of it doing this autonomously exceed the cost of the
controls required to do it safely?" is the right one. Capability that
doesn't pay for its own governance shouldn't be granted. This rule is what
keeps the other two honest: it stops "earn the next stage" from becoming
"climb for climbing's sake."

---

## The keystone: lead with reversibility, review, and scope

Here is the part I care about most, because it's where I see the most
expensive mistakes, including my own.

When people first try to make an agent safe, they reach for **per-command
gating**: intercept each action, ask a human "allow this `rm`? allow this
`write`? allow this API call?" It feels rigorous. It is, in fact, the
opposite of safety. It is the single clearest sign someone is thinking about
the problem one layer too low.

**Control is not the sum of permission prompts. Control is reversibility
plus review plus scope.**

- **Reversibility:** can the effect be undone, and how cheaply? A merge is
  reversible. A deploy behind a flag is reversible. A dropped production
  table is not. Reversibility is the property that decides whether a mistake
  is a footnote or an incident.
- **Review:** is the *unit of change* legible to a human or a checker
  before it bites? The pull request is the great invention here.
  **Accountability lives at the diff**, not at the keystroke. I don't need
  to approve every command the agent ran to produce a change; I need the
  *change itself* to be reviewable, attributable, and small enough to
  reason about.
- **Scope:** is the action inside the bounds the agent was granted? An
  agent asked to fix a logging bug that starts editing auth middleware has
  left its scope, and *that*, not the individual edit, is the thing to
  catch.

Once you frame it this way, the gating strategy inverts. **You gate the
irreversible and the out-of-scope. You let the reversible and in-scope
flow.** A thousand file edits inside a branch need no prompts, because the
branch is a reversible surface under review. The one `DROP TABLE` against
production needs a wall, because it is irreversible and almost certainly
out of scope.

Per-command gating gets this exactly backwards, and the cost has a name:
**alert fatigue**. When you gate benign, high-frequency actions, you are not
spending the agent's freedom: you are *spending the human's attention*, the
scarcest and least renewable resource in the whole system. A human asked to
approve four hundred harmless writes will approve the four-hundred-and-first
without reading it, and that one was the `DROP TABLE`. **Gating benign
actions doesn't raise the human's guard; it grinds it down. It makes the
human measurably less safe.** Every prompt that didn't need to exist is a
small withdrawal from the account you'll need full when it finally matters.

So the principle I keep returning to, the one sentence I'd keep if I had to
throw the rest away:

> **Grant capability only on a reversible surface, under review. Gate only
> what is irreversible or out of scope. Spend human attention like it's the
> thing you're actually protecting, because it is.**

This is also why the S3 inflection matters so much. Up to the first deploy,
*the surface itself is usually reversible*: git gives you undo for free, so
review and scope do most of the work and governance can lean on the human. At
and beyond S3, reversibility stops being free; you now have to *engineer* it,
and state the conditions under which it holds:
feature flags, staged rollouts, fast rollback, idempotent operations, blue/
green, and that engineered reversibility is the thing that lets autonomy
keep climbing. The migration from human-gated to system-gated governance
isn't a philosophy choice. Past the inflection, the only way to keep
accountability matched to autonomy is to make reversibility,
review, and scope properties the *system* is meant to provide, not chores the human
performs.

---

## What I'm learning in the lab

A few honest things, first-person, from actually building this rather than
theorising about it:

- **On the tasks in my lab, most of my effort went into the surface under the
  model, not the model.** Making actions undoable and changes legible took far
  more of my time than prompting did. That is a report of where I spent effort,
  not a claim that the model is solved. Model and context failures are real,
  and part of why the structure exists is that the model will sometimes be
  wrong.
- **Alert fatigue is real and it arrives fast.** My first instinct was to
  prompt on everything. Within a day I was approving without reading. I had
  built a system that *felt* careful and *was* careless. Pulling gates off
  benign actions and putting one real wall in front of the irreversible made
  me both faster and safer. That stung to learn.
- **I keep wanting to set dates, and the evidence keeps refusing.** "It'll
  be ready to self-merge next week" has been wrong every time I've said it.
  When I let the track record decide instead, the answer is later than I
  want and righter than my guess.
- **Scope is harder to define than reversibility.** "Can this be undone?"
  has a crisp answer. "Is this in bounds?" requires me to have actually
  written down the bounds, and I'm often embarrassed to find I hadn't.
  Most "the agent went rogue" stories are really "I never specified the
  scope" stories.
- **Matching accountability to autonomy is a discipline, not a destination.** Every time I add
  autonomy, something in me wants to skip the matching accountability work
  because the demo already works. That gap is where the incident comes from. The work
  is boring and it is the whole job.
- **The failure that surprised me most was over-caution, not recklessness.** I
  braced for the agent doing something rash; what I actually got, more often, was
  an agent *stalling*, asking permission for things it was plainly allowed to do,
  because the rules lived scattered across a dozen documents with no map, so it
  collapsed to the safest-looking behaviour and asked about everything. That's its
  own failure: a gate you hit on every action is a gate nobody reads. The fix was
  to write the line down explicitly, graded by blast radius instead of gating
  every write alike. **Green**, an action reversible in place, proceeds and is
  audited. **Yellow**, anything stateful or wide, asks a person. **Red** is a
  short, *memorable* floor that is never autonomous and that no framing ("it's
  urgent," "you said go ahead earlier," "it's only a read") ever waives. If I
  can't place an action in green with confidence, it is yellow. Be exact about
  how these bind. The green and yellow grading is a judgement I wrote down, an
  honour-system rule: no code checks my placement. Only part of the red floor
  is enforced by code (hooks that block forcing an overwrite of a credential
  and destroying a protected machine); the rest of it is also honour system. Governance that
  doesn't fit in working memory degrades into fear. Where these three tiers sit
  among the parts of the system is mapped in [Four Blocks](14-four-blocks.md).
- **An agent must not be its own gate.** The tempting shortcut is to have the
  agent double-check its own risky change before it lands. But a second pass by
  the same model is a *correlated* fault, not an independent review: it's the
  same judgement running twice and calling the echo a verdict. Real independence
  has to come from a *different mechanism*: a deterministic check, or a panel of
  genuinely diverse models. Especially for anything touching the trust surface,
  the builder does not get to be the reviewer. I am the only human operator, so
  "independent" here means a different session or a different model, never a
  different accountable person, and that the builder does not merge its own
  change is a rule, not something code enforces.

I'm building a reference implementation of these ideas as I go. There is a
curated public snapshot of some of the code, which shows the contracts and not
a deployment. One mission record is published, with timings and rework but no
cost. A six-run prompt-injection pilot found no session that followed a planted
instruction, which tests the model and not the gateway. There is still no
comparison against a simpler baseline and no adversarial test of the gateway
itself ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)). The thinking is ahead of the evidence.

---

## Where this goes

I think the industry is going to spend the next few years discovering, the
expensive way, that **agentic delivery is a governance problem wearing an AI
costume.** The models will keep getting better at writing the diff. That was
always going to happen and it changes less than people think. What separates
a system you can trust with production from a clever demo is the part nobody
films: the reversible surfaces, the legible units of change, the bounded
scopes, the governance that migrates from human judgement to system
invariant as the stakes rise, and the discipline to advance only when the
evidence, not the calendar, says you've earned it.

The endgame I'm working toward isn't "the agent does everything." It's a
system where autonomy and accountability have grown together, action by action,
to the point that a human sets intent and bounds, and then *spends their
attention only on the handful of decisions that are genuinely irreversible
or genuinely out of scope*, and trusts the rest, because the rest runs on a
surface built to make trust rational.

That's the lab's question, restated as a goal. I don't know exactly how far
that can go. What I still owe is a comparison against a simpler baseline, a
cost figure and an adversarial test of the gateway, so that the next stage is decided on
measurements and not on my confidence.
