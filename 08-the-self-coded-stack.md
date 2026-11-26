# One Stack, Reproduced: Image-First Delivery for Agent-Built Software

*An essay from a personal engineering lab: the thinking, not the tooling.*

I run a small lab. It is not a product and not a company; it's where I test,
with my hands, the claims I'd otherwise only have opinions about. One of those
claims is the seductive one everybody is making right now: *let the agent build
the services.* Give it a task, it writes the code, it ships a thing. The demos
are real. What the demos hide is the bill that arrives a month later, when the
agent has built not one service but forty, each one slightly different, and you
are the only person who understands any of them, and you don't, really, anymore.

That bill is what this essay is about. My claim, sharpened by the lab: **the
hard problem in agentic delivery is not generation, it's reproducibility.** An
agent that can write software faster than you can read it is a drift machine
unless the ground underneath it is reproducible by construction. Reproducibility
is not a nice-to-have you bolt on once things get serious. It is the
*precondition* for letting an agent ship at all.

---

## The proliferation problem

Here is the thing nobody warns you about. When a human builds services, the rate
is self-limiting: a service is expensive to write, so you write few, and the few
tend to converge because the same tired person makes the same choices. Agents
break that governor. The marginal cost of a new service collapses, you suddenly
have many, and *heterogeneity becomes the dominant cost*, because each new
service is an independent draw from the space of "plausible ways to do this."

Left alone, an agent will give you a service in one language because the example
it found used that language, another in a different runtime because the task
"felt" like a fit, three ways of reading configuration, and a deployment story
per service invented on the spot. None of it is wrong. All of it is *different*.
And difference, at volume, is the thing that kills you, not because any one
service is bad but because the **cross-product of "N services" × "M ways of
doing everything"** is the surface you now have to operate, debug, and patch. The
agent paid the writing cost once per service; *you* pay the heterogeneity cost
forever.

So the first decision is not a tool. It's a refusal: **I will not let the system
diversify.**

---

## One canonical stack, and a small library of my own conventions

The discipline I landed on is blunt: **choose one stack and make everything that
direction.** One backend language and runtime. One UI stack. One spec layout.
One way to read config, emit events, expose health. New work is that stack;
existing work migrates *opportunistically*, when it's already being touched,
never rewritten for its own sake. The point is not purity: it's that when I (or
the agent) open any service, the shape is already known, and the cognitive cost
of "what is this" is gone before I read a line.

There's a benefit hiding in "one language" that took me a while to name: when the
whole stack compiles, *the compiler becomes the reviewer*. In an agentic loop,
where I am not reading every diff, a strongly-typed build that fails loudly is
doing review work that would otherwise fall on a human who isn't there. Choosing
a stack that shifts errors left lets the machine catch the agent's mistakes
instead of production catching mine.

But a canonical stack is not enough, because the same cross-cutting concerns
recur in every service: the event-publishing boilerplate, the worker-loop
skeleton, the web-host conventions. The wrong instinct here, and the one agents
reach for constantly, is **copy-paste**: the agent finds the pattern in service A
and pastes it into service B. Now you have two copies that will drift, and by
service F you have six. Worse is the variant I had to explicitly forbid in the
lab: **vendoring a third-party utility library**, copying someone else's code
in, then editing it locally. You inherit their choices, you fork them silently,
and you can never cleanly take their updates again.

So the rule became: **factor the cross-cutting conventions into my own small
library, publish it as a versioned package, and consume it as a dependency:
never copy-pasted, never vendored, never forked from someone else's code.** If a
reference library out there does something well, I *study* it and write my own
clean version under my own namespace; I do not depend on it and I do not absorb
it.

That choice of "versioned package, restored from a registry" over "source
reference, recompiled in every build" matters more than it looks. A restored
package is identical, bit-for-bit, everywhere it's used. A recompiled source
reference re-introduces, at the library layer, exactly the per-build variation I
spent the whole stack decision trying to eliminate. Versioned packages are how
"shared code" stops meaning "shared drift."

---

## Image-first: build the artifact once, deploy *that* artifact

Now the deploy. This is where most reproducibility stories quietly fail, because
people say "reproducible" and mean "I can run the build again and probably get
the same thing." Probably is not reproducible.

The rule I hold is **image-first**: a service is built into an immutable artifact
*once*, that exact artifact is what gets deployed, and **nothing is ever rebuilt
at deploy time.** The artifact is content-addressed, identified by a digest, not
a moving tag, so the thing I tested and the thing that runs are provably the
same bits. Not "the same source rebuilt." The same *bits*.

The failure mode this kills has a shape I've watched happen to others and, once,
to me: the build runs as part of the deploy, the deploy host has a slightly
different toolchain or pulls a slightly newer dependency, and the artifact that
lands is subtly not the one anybody reviewed. With an agent in the loop this is
catastrophic, because no human remembers what "should" be there to notice.
Image-first removes the question. The build happens in one place, on a code
change, and produces a digest. Deploy is "go run *this digest*," full stop.
Rollback is "go run *the previous digest*": atomic, no rebuild, because the
previous artifact still exists exactly as it was.

```
  code change ─▶ build once ─▶ immutable artifact (addressed by digest)
                                      │
                                      ▼
                deploy = "run THIS digest"   (never rebuild)
                rollback = "run THE PREVIOUS digest"  (still exists, unchanged)
```

---

## Reconcile from a release *event*, not a deploy *script*

If the artifact is the *what*, the next question is the *how*, and here the trap
is to write a deploy as a sequence of imperative steps. Steps drift. Steps assume
a starting state. Steps run differently the second time. An agent generating
deploy scripts will generate forty subtly different ones.

So deployment, in the lab, is **declarative and event-driven.** A successful
build emits a single release event ("version V of service S is published, here
is its digest") onto a durable log. Each host runs a small reconciler that
subscribes to those events and makes the running system match the desired state
the event describes. It pulls the digest, renders the run-manifest, ensures
config is present, and (re)starts the service. There are no imperative deploy
steps anywhere. There is a *desired state* and a loop that converges to it.

The properties that fall out of this are the whole reason to do it:

- **First deploy and Nth deploy are the same path.** There is no separate
  "bootstrap" ritual that places things by hand the first time and a different
  "update" ritual after. Onboarding a service is "add it to a host's ownership
  list"; the reconciler does the rest, identically, every time.
- **Idempotence is free.** If the desired state already matches, reconciling
  produces no change: no empty restart, no churn. Re-delivering the same event
  is a no-op, which means a host that was offline simply catches up when it
  returns.
- **The deploy carries its own truth.** I let the release event carry not just
  the digest but the run-manifest itself, so the event is *self-sufficient*: a
  host needs no side knowledge, no hand-placed files, no out-of-band git pull, to
  act on it. One auditable artifact says everything about what to run.

The reconciler treats deployment as three independent declarative inputs: the
code (the digest-addressed image), the run-manifest, and the host-specific config.
Each is changeable on its own, none requiring a rebuild of the others. Change
config? Re-render, no rebuild. Change how it runs? New manifest, no rebuild.
Change code? *That* alone produces a new image. The separation lets each axis
move at its own pace without disturbing the others.

Two sites run these same playbooks and the same reconcilers. Because the
platform that deploys is itself something that can be down, there is also a
repair path (I call it degraded mode) that gets a site's platform back up by a
smaller, hand-checkable route, after which the normal path takes over again.
The [four blocks](14-four-blocks.md) essay puts this in context: the platform of
services is one block, and the applications I build sit on top of it.

---

## Reproducible-from-recipe, even for software I didn't write

Not everything in a real system is code I authored. There's always third-party
and appliance software (a database, a media server, an off-the-shelf gateway)
that I run but did not write. The naïve extension of "image-first" is to
re-package *those* into my own artifact format too. I tried that thinking and
rejected it.

Re-packaging someone else's shipped software into my format is custom work that
buys me nothing and costs me forever: I now own a translation layer that must be
re-done every time the supplier ships an update. The reproducibility I need from
third-party software is different. **Keep the vendor's artifact exactly as shipped,
but make its deployment reproducible from a tracked recipe plus a snapshot.** A
declarative recipe (version-pinned, secrets from the store, no hand-edits) that
can rebuild the thing from scratch, plus a snapshot to roll back to, gives me the
property that matters, *I can reproduce this host*, without the burden of
pretending I authored it.

The real test isn't "is everything in my image format." It's: **is every running
thing reproducible from a tracked source, with nothing mutable-and-untracked
anywhere?** Code I write earns reproducibility as an immutable image; software I
merely run earns it as a tracked recipe plus a snapshot. Both pass; neither
rewrites what the supplier ships. The sin I'm hunting is not "uses a vendor
binary" but "exists only because someone, once, did something by hand that
nobody recorded."

---

## Why this is exactly what makes letting an agent ship *safe*

Everything above sounds like ordinary release engineering, and it is, but its
*purpose*, in an agentic lab, is not tidiness. It is safety.

An agent is safe to let ship in direct proportion to how cheaply its mistakes can
be undone and how legible its changes are. Reproducibility manufactures both:

- Because the artifact is immutable and digest-addressed, **rollback is trivial
  and total**: go run the previous digest, which still exists, unchanged. A bad
  version shipped is a footnote, not an incident.
- Because deploy is declarative reconciliation from an event, **there is no
  imperative blast radius**: the agent doesn't run a bespoke script that could do
  anything; it bumps a version and emits an event, and the system converges to a
  described state.
- Because the fleet is one canonical stack with shared libraries, **a change is
  legible**: I can reason about what the agent did, because the shape is one I
  already know, not a snowflake I have to learn under incident pressure.
- Because everything I declare is reproducible-from-source, **drift in what is
  declared gets caught**: the gap between "what's running" and "what's
  described" is detectable and closeable. That is narrower than it sounds. A
  register proves its own shape, not its completeness. Something that runs and
  was never declared is invisible until someone counts, and a count is what
  found the software nobody was updating (see
  [Field Lessons](20-field-lessons.md)).

Put plainly: an agent on a *mutable, hand-deployed, heterogeneous* substrate is a
liability. Its mistakes are irreversible-ish, illegible, and compounding. The
*same agent* on a reproducible, image-first, declarative substrate is something I
can trust with a deploy, because the worst it can do is land a known-bad artifact
I revert with one event. **The substrate is the safety. Reproducibility is what
converts "the agent can ship" from reckless to rational.**

---

## What I'm learning in the lab

A few honest things from building this rather than diagramming it:

- **Heterogeneity arrived faster than I expected, and from me.** Before I blamed
  the agent, I noticed *I* was the one reaching for a different tool "just this
  once." The canonical-stack rule binds the author as much as the agent; most of
  its value is in the times it stopped *me*.
- **Copy-paste is the seductive failure.** It's faster in the moment every time,
  which is exactly why it wins until it doesn't. Forcing cross-cutting code into a
  published package felt like over-engineering right up until the third service
  needed a fix and I changed one version instead of grepping for six copies.
- **"Rebuild at deploy" hides until it bites.** It works on the happy path, which
  is how it earns trust it doesn't deserve. The day a deploy-time build pulled a
  different dependency than the tested build is the day I understood why "the same
  source" and "the same bits" are not the same sentence.
- **Re-packaging vendor software is a strong, wrong temptation.** It feels like
  consistency; it's actually a maintenance burden invented to satisfy an
  aesthetic. The recipe-plus-snapshot path is less satisfying and far more durable.
- **The boring part is the whole part.** None of this is clever. It's just
  *refused shortcuts*, made structural so they can't be taken, and that, it
  turns out, is what "you can let the agent ship" is actually made of.
- **A backend behind a shared gateway is not a one-step deploy, and the obvious
  health check lies.** When the thing you're swapping sits behind a front door
  that pins its tool schema at connect-time, "restart it and call it once" quietly
  ships a broken fleet: a fresh call succeeds against the new backend while every
  existing client is still *advertised* the old shape. The canonical deploy is
  three steps: restart the backend, safely re-read the gateway so it re-learns
  the schema, and then assert the *advertised* surface, not merely that a call
  returned. A call-canary false-greens here, which is the most dangerous kind of
  green: the one that confirms the thing you didn't actually check.

I'm building this out as I go. It's in-progress and not something I'm pointing
anyone at. The discipline is ahead of the polish, which is the right order.

---

## Where this goes

A lot of teams are about to learn, expensively, that the agent was never the
bottleneck and never the risk. The substrate was both. You can make the model
write ten times the software; if the ground it lands on is mutable,
heterogeneous, and rebuilt-on-deploy, you've built a faster way to manufacture
drift and called it progress.

The version I'm working toward is the unglamorous inverse: one stack so
everything is legible, shared conventions as versioned packages so nothing
drifts, immutable artifacts so the thing that runs is the thing that was tested,
declarative reconciliation so deploys have no imperative blast radius, and
recipe-plus-snapshot reproducibility for the software I didn't write. None of it
is about the agent. All of it is what *earns* the right to let the agent ship.

Reproducibility first, autonomy second, in that order, on purpose. The lab keeps
confirming it's the only order that holds.
