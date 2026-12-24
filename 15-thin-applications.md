# Thin Applications: Built On the Platform, Never Around It

*An essay from a personal engineering lab: the thinking, not the tooling.*

An agent session built me a working application in the time it takes to drink
a coffee. The unpleasant part came that afternoon, when I opened the code (in my
personal lab) and found that it had quietly built a small private platform
inside itself.

It had its own way of knowing who the user was. It had a credential pasted
into a config file. It had copied a table out of another system so that it
could query it quickly. Nothing in it was malicious. Every line was a sensible
local answer to a local problem. Together they meant that this application
could do things the rest of my system could not see, could not audit and could
not turn off.

That is the risk I want to write about. When applications become cheap to
build, the cost moves. It stops being the cost of writing the screen and
becomes the cost of every application re-deciding what identity, secrets, data
and audit mean.

---

## What "around the platform" looks like

I call the failure going *around* the platform, and it has a recognisable
shape. There are three common moves.

The first is **the quick credential**. The application needs to call a service.
The legitimate route is to ask for an identity, get a scoped grant, and let the
secret live in the place secrets live. The quick route is to take a token that
already works and put it where the code can read it. It works on the first try.
It also means the application now holds a standing privilege nobody decided to
give it, and the audit trail shows a generic caller instead of a named one.

The second is **the private copy**. The application needs some data that
another system owns. Asking the owner for a proper way to read it takes a
conversation. Exporting a table into the application's own store takes ten
minutes. From then on there are two versions of the truth, and the copy begins
to age the moment it is made. Nobody is told it exists, so nobody refreshes it,
corrects it or deletes it when the original changes.

The third is **the side door**. The application needs to do something that a
rule says needs a person's approval, or needs to go through the gateway all
agent calls cross. The side door is a direct connection that skips the step.
It is rarely a deliberate bypass. It is usually just the shortest path, and
the shortest path happens to avoid the checkpoint.

Why is this tempting? The platform path has a visible cost and the around path
has an invisible one. Onboarding takes effort today, and the debt from skipping
it arrives later, in a form nobody connects back to the shortcut. An agent
optimises for a working demo, and a working demo is exactly what the shortcuts
produce.

The [four blocks](14-four-blocks.md) exist so that identity, secrets,
certificates, deploys, audit and the event bus are decided once. An application
that rebuilds any of them is not adding a feature. It is forking the platform.

---

## Thin by design

The answer I have settled on is simple to state. An application should be
**thin**: it plugs into platform services and keeps only its own logic.

Thin does not mean small or simple. An application can be large and still thin,
as long as everything it holds is something only that application should hold.
Its rules, its workflow, its presentation, its particular view of a business
problem. Everything else is borrowed from the platform on purpose:

- Who is asking comes from the identity service, not from a login the
  application invented.
- Secrets are fetched at the moment of use from where they are kept, and never
  appear in the application's repository or its config.
- Every action an agent takes through the application crosses the same
  gateway as any other agent call. The gateway's decision on which identity may
  call which tool is enforced there, so the application does not have to write
  it.
- Data comes from a shared place that owns it, not from a copy.

The test I use is a deletion test. If I removed the application tomorrow, what
would I lose? In a thin application, its logic and its screen, and nothing
else. A thick one leaves orphaned credentials and stale copies behind.

Governance as code states this rule for the whole system, with an honest label
for how it is enforced. Here the label is mostly **reviewed**, not
**mechanised**. A reviewer can see a pasted credential or a private copy of a
table in a diff. Nothing stops the code from being written.

---

## Two faces, one answer

The second idea matters as much as the first. An application has two faces.

One face is for people: a screen, designed for a journey, usually on a phone.
The other is for agents: a set of tools, each with a name, a typed input and a
typed result. There is also a third way to reach the application that sits
between them. A person can ask an AI assistant a question in plain language,
and the assistant calls the application's tools to answer. The person never
sees a tool call. They see a reply. But the reply came from the same tools an
agent would have used directly.

That third route is a first-class consumer. The tool face is not only for the
agents I run. It is also how a person who never opens the screen uses the
application.

Agents should use an application only through those tools, and the tools should
cross the [agent corridor](10-the-tool-plane.md) like every other agent call.
That gives each call the three questions the corridor always asks. May this
identity call this tool? What does this call do: read, write or touch a
secret? Must a person be asked first? The first question is enforced by code
today, and so is the second for what a command does. The third is enforced only
for a short list of commands that wait for my approval, and by two hook blocks.
Beyond that, a layer in shadow records what it would have decided and blocks
nothing. The application does not
implement any of them. It declares what each tool does, and the corridor
applies that. The [trust plane](03-the-trust-plane.md) essay describes why I want that
answered in one place and not once per application.

An agent should not scrape the screen, call a private endpoint or open the
application's database. Each would be a side door. The tool face exists so
that an agent has a sanctioned way in that is as convenient as the shortcuts.
Choosing that path is a rule I hold myself to, not something that stops a
session from taking another.

If an application has two faces, there is a risk that they disagree. The screen
shows one number and the tool returns another. The cockpit says a task is done
and the assistant reports it is still open. Each face can be correct by its own
logic and the pair can still be wrong, because a person reads one and an
agent reads the other and they then make decisions on different facts.

So I treat **same answer for a person and for an agent** as a design
requirement, not as a hope, and I test it with a same-answer check. It is
narrow on purpose. It takes a question the check has been wired for, asks it
through the screen's data path and through the tool, and compares the results.
The two callers hold equivalent permissions, because a difference caused by
redaction or scope can be correct: access control and consistency are different
properties. The answers must come from the same data version or within a stated
freshness window, and structured results are compared after normalisation, so
formatting does not count as a difference. A real difference is a defect,
reported like any other failing test.

The check runs on demand. It measures agreement on the covered set, nothing
more. Both faces read from the same source and share the same logic, so it
mostly catches a field or rule added to one face and forgotten on the other. It
cannot prove the answer is *right*. It shows the two faces agree on those
questions, a weaker and still useful claim.

The [control room](19-the-control-room.md) is the application I use to try this.
Its screen shows a person what needs a decision, what work is running and how
the parts connect. People and agents hold separate identities and credentials
and reach the same services through the one gateway, and an agent never borrows
a person's credential. The same-answer check compares what the cockpit shows
with what an agent receives for the questions it has been wired for. If a
status ever looks different in the two places, the likely cause is two code
paths where there should be one, and the check is what would show it.

---

## Where a thin application gets its data

An application that is thin about identity and secrets can still be thick about
data, and that is where the temptation to build a private pipeline is strongest.
The application needs current business state. The easy answer is to write a
job that pulls it, shapes it and stores it. Then the next application writes
the same job, slightly differently.

Here I am describing a design, not something I run. The [Data
Spine](16-the-data-spine.md) is a design study. It does not run in my lab. What
follows is how I think a thin application should consume it if it existed, and
it is open to being wrong.

The idea is that data would be published once, kept current by key, and served.
A thin application would then have two honest ways to get what it needs. If it
wants to look something up or show it, it would read a **shared live view**,
over SQL or REST, that someone else owns and keeps current. If it must react
when something changes, it would subscribe to an **event stream** and handle
each event. In both
cases the application does not run its own ingestion. It does not decide how
raw data becomes something usable. A data domain did that once and owns it.

The costs are real and I want them on the page. Shared views need versioned
contracts, because a change to a view is now a change to every application that
reads it. A hot path may still need a local cache, which brings back a small
version of the private-copy problem, so the cache has to be explicit and
disposable. Event streams force a choice between exactly-once delivery, which
costs latency, and at-least-once, which means the application must handle a
repeated event without harm. The application keeps that obligation. The
platform cannot take it away.

---

## What stays in the application

If the application borrows identity, secrets, audit and data, what is left is
the part that justifies having it. I expect three things to stay.

**Business logic.** The rules that make this application different from any
other. How a request is prioritised, what counts as overdue, how two inputs are
combined into a recommendation. The platform has no opinion on these and should
not.

**Stateful logic where it truly needs it.** Some applications must hold state
of their own: a workflow that spans days, a negotiation between steps, a draft
that is not yet a fact. I do not pretend everything can be stateless. The rule
I keep is that state belongs to the application only when it is *the
application's own* state. State about the business, which another system could
also want, belongs in a shared place. A draft is the application's. An order
is not.

**The presentation and the tool contract.** The screen is shaped by a journey.
The tools are shaped by what an agent may usefully ask. Both are part of the
application's logic, and both are where most of the design effort should go.
That is the same order I argue for in [journey-first
design](05-journey-first-design.md): the journey decides what the screen and
the tools are for, and only then does anyone build.

---

## What this does for prototyping

I came to this because I wanted the Factory to prototype quickly, and I expected
speed and safety to pull in opposite directions. Thin applications are the
reason they do not.

The loop I use has four steps. A person and a designer session work out the
**journey**: who is using this, what are they trying to do, what decision do they
need to make. The builder then makes a **request to the platform** for what the
journey needs: an identity, a view, a topic, a tool declaration. The platform
either already has it or the request becomes its own small piece of platform
work. Then the builder writes the **thin application** on top. Finally a
**separate review session** reads the result. The session that built the change
is not meant to merge it; that is a written rule, not something code enforces,
and there is one human operator behind every session.

What makes this fast is that the builder is no longer deciding how to do
identity, secrets or audit. Those are already answered, so the application
is mostly logic and layout, which is the part agents are good at. What makes it
safe is that the review has a short checklist with a clear shape: no private
credential, no private copy, no side door, and the same-answer check passes.
A reviewer can read a thin application and be reasonably sure of what they
are approving.

Platform requests have to be cheap. If asking for a view takes two weeks, the
builder will route around it and the argument fails.

---

## What I'm learning in the lab

Some things I can state as observed, and some I cannot.

- **The shortcut appears in the first draft.** When an agent builds an
  application without being told otherwise, a pasted credential or a copied
  table is common. The rule has to be given to the session in advance and
  checked at review. It will not appear by itself.
- **A same-answer check is cheap to keep.** In my lab it has so far reported a
  match on what it is wired to compare. Its value is that a difference would be
  found by the check, and not by a person who trusted the wrong face.
- **Thin is a direction, not a state.** Every application I look at carries some
  private plumbing I would prefer it did not. The question is whether the
  amount is falling.
- **Unproven: what onboarding costs.** I do not know what it costs a team to
  bring an existing application to the corridor, and then to shared views. My
  lab has a handful of applications and one person. A team with a large
  inherited estate will find awkward cases I have not met, and the effort may
  be large enough that thinness becomes a migration programme and not a design
  habit.
- **Unproven: shared views at scale.** The Data Spine is a design study. I do
  not know how well versioned contracts hold up when many applications read
  the same view, or how often a hot path will need a cache that quietly
  becomes a copy again.

I have a working reference for the control room and its same-answer check, and
a curated public snapshot of some of the code shows the contracts and not a
deployment. The shared-data side of this essay is still on paper.

---

## Where this goes

I think the next few years will produce a great many applications that are
cheap to build and expensive to own. Each will carry its own small identity
system, its own secrets, its own copy of the data, and its own idea of what to
log. Those costs are not visible when the application is created. They arrive
when something has to be rotated, corrected, audited or turned off.

The answer I am working toward is applications that are thin on purpose. They
borrow identity, secrets, audit and, if the design study ever runs, data from
the platform. They keep their own logic. They present two faces, a screen and a
set of tools, and an on-demand check compares the two on the questions it
covers.

The next concrete step is to run that check on more of the control room's
questions, and to run a review of a few applications against the three-item
checklist: no private credential, no private copy, no side door.
