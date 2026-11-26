# The Data Spine: Publish Once, Keep It Current, Serve It

*An essay from a personal engineering lab: the thinking, not the tooling.*

Ask three systems whether a library loan is overdue and you can get three
answers. This essay, from my personal lab, is different from most of the others
in one respect, and I want to say so before anything else: **it is a design
study.** The data platform I describe here does not run in my lab. I have reasoned about it,
drawn it, and argued with it on paper. I have not built it, and parts of it I
cannot yet defend with measurements. Read it as architectural thinking under
validation, not as a report from a running system.

The idea I keep coming back to is small. Most estates hold many copies of
"now". A loan's status lives in the application that recorded the loan, in the
copy a reporting job made last night, in the cache next to the web front end,
and in whatever an assistant pulled into its context this morning. Each copy
was sensible when it was made. Together they are a standing disagreement about
what is true. A data platform of this kind would publish each fact once,
keep business state current as events happen, and serve it where it lives, so
that applications and agents stop copying state.

My motto for it is three short verbs: publish once, keep it current, serve it.

---

## Where the copies come from

The examples are invented: a public library with members, loans, returns and
several branches.

The starting point is ordinary. Each application owns its data. The lending
system has its tables, the returns system has its own. When a third
application needs to know which loans are overdue, someone builds an interface
between it and the first two. The next consumer needs another interface. The
count of connections is the number of producers times the number of consumers,
and every one of them is a small piece of code with its own failure modes, its
own schedule and its own idea of what a field means.

The arithmetic is the argument for a backbone, with a limit. In this design
every producer would publish its facts once to one shared spine, and every
consumer would read from that spine. That would turn the count of *transport*
integrations from producers times consumers into producers plus consumers. It
would not remove the other work. Consumers can still need different joins,
different meanings and different contracts, and that work stays with whoever
owns the meaning, as a later section describes.

I call that backbone the Data Spine. It is not one product or one box. It is
meant as the container for three planes that I describe below, and the name is
a reminder that things attach to it from the side.

---

## Cleaning once, at the source

Raw data is rarely fit to use. Fields arrive in three formats, identifiers
disagree, and some records are duplicates of others. In most estates every
consumer cleans the same data again for itself. Ten consumers means ten
cleaning jobs, ten slightly different results, and ten arguments about which
number is right.

The design move is to do that work once, at the source. Each data domain would
take its own raw data and turn it, once, into a cleaned and conformed form. I
use the word silver for that stage: no longer raw, not yet shaped for one
particular report. The domain that knows the data best would own the quality of
its silver. The people running the lending domain know what a renewed or
cancelled loan looks like. Nobody downstream should guess.

That ownership is the part I care about most. A conformed stream with a named
owner is a thing you can hold to account. A cleaned table in somebody's
private pipeline is not. Once silver is published, nobody downstream would
ingest and clean it again. They would consume it, and when it is wrong, they
would know whom to tell.

This is also where data contracts would earn their place. The owner states what
the stream contains and what it promises, in a form a machine can check. A
change that would break a consumer fails before it ships rather than after.

---

## The gap that streams leave open

A clean stream of events solves the copying problem for the facts themselves.
It does not solve it for what applications do with them.

Consider the question "which loans are overdue, and for which members?" The
answer needs a stream of loans, a stream of returns at the desk, and a rule for
when a loan counts as overdue. Every application that wants this answer
subscribes to both streams, joins them, and keeps the running result in its own
local store. That is a long, stateful computation: it has to survive restarts,
handle events that arrive late or out of sequence, and stay correct as the
rules change.
Written again in each application, by different people, it becomes a new
family of copies. The estate has traded copies of raw data for copies of
derived state, which are harder to spot because each looks like a feature.

So streams alone are not enough. The state that sits between "an event
happened" and "an application needs an answer" still has no home.

---

## The Streamhouse: state kept current, next to history

The answer I am reasoning toward is an open, vendor-neutral pattern I call the
Streamhouse. It is a way to arrange things, not something to buy. In this
design the Streamhouse would keep business state current by key. There would be
one current record per loan, per return, per member, updated as each event
arrives. That record would be served as a live view, so an application asks for
the overdue loans and reads the answer instead of rebuilding it.

Beside that would sit an analytical plane. Its relationship to the streams is
the second half of the pattern. Streams would land in the analytical plane as
tables, continuously, so both sides start from the same input and not from a
nightly copy that someone has to remember to check. Sharing input does not
make the two sides agree. They would need an explicit contract: how far the
analytical side may lag the streaming side, how the two are reconciled, and how
a backfill is run when one of them is wrong. I have not defined those numbers.

That gives three kinds of question, and each would have a natural home.

The state right now belongs in the Streamhouse: what is the status of this loan
at this moment. The last few hours is a question about recent events and
movement: how many returns in the past hour, how is the backlog at the desk
trending. Years of history belong in the analytical plane: which branches grew,
what did last year look like. A mistake I would expect is answering all three
from one store, usually the analytical one, and then wondering why the "now"
answer is a day old.

The Data Spine, then, would contain the streaming plane (where events flow),
the Streamhouse (where state is kept current and served as views), and the
analytical plane (where history accumulates and is queried at scale).

---

## Four ways to serve

A fact published once still has to reach different kinds of reader, and they
do not want the same thing. I have settled on four ways to serve.

An application that must react to something, such as sending a reminder when a
loan becomes overdue, would read an event stream. It wants to be told.

An application that needs the current picture would read a live view, over SQL
or over REST. It wants to ask. This is the case the Streamhouse is designed for.

An agent would read through MCP tools, behind the agent corridor. It wants to
ask in a way that is checked, scoped and recorded. The next section explains
why this is a separate door.

Analytics would run queries at scale against the analytical plane. It wants to
scan a great deal of history cheaply, and it does not mind waiting a little.

Four ways in, one set of published facts, so readers start from the same
input. Whether "overdue" then means one thing everywhere is a question about
meaning.

---

## Who owns the meaning of "overdue"

Shared facts do not settle shared definitions. The loans domain publishes a loan
and a due date. The lending desk says a loan is overdue the day after the due
date. A children's reading programme, run by a different application, gives a
grace period of two weeks and never wants those loans flagged earlier. Both are
legitimate, and both use the word.

In this design the domain that owns the loan facts does not own every rule built
on them. The rule is owned by the application whose behaviour it drives, and it
is published as a named, versioned definition, say `overdue.desk` and
`overdue.reading-programme`, each with an owner and a contract. A view that
serves one never silently replaces the other, because a change to either is a
change to its own version. Nobody forces the two to converge. A reader chooses a
definition by name, and a reviewer can see which one it chose.

What I cannot say is whether people would keep to this. A single "overdue" is
tempting, and the quiet override is how it would creep in.

## Why agents need their own door

I could have said agents are just another consumer and given them the SQL
endpoint. I decided against it, for reasons that come from the rest of my lab.

A person who runs a query is accountable. If the query reads something it
should not have, there is someone to ask and a consequence that lands on a
name. An agent is not accountable in that sense. It acts on a prompt and a
context, and it can be wrong with great confidence. That does not make it
untrustworthy by nature. It means accountability has to be built around it,
because it cannot be assumed to come with it.

Roles help, but only partly. A role grants permissions: this identity may read
this table. It says nothing about behaviour: how much, how often, for what
purpose, and in what combination with other reads. A permitted read pattern for
a person can be a worrying one for an agent that issues ten thousand of them.

An endpoint has a similar limit. It tells an agent what can be called. It does
not tell it what the data means. A column named "status" with a handful of
integer values is callable, and still opaque. An agent that guesses the
meaning will guess fluently.

So in this design agents read through the corridor, the same one that governs
every other agent call, as described in [The Trust Plane](03-the-trust-plane.md)
and [The Tool Plane](10-the-tool-plane.md). Each data view would be exposed as a
typed tool. The corridor asks whether this identity may call it, what the call
does, and whether a person must be asked. Beside the data would sit a meaning
layer, a description of what each field and each view stands for. I treat that
meaning layer as an idea I believe in and have not proven. It is the subject of
[The Knowledge Service](17-the-knowledge-service.md), and I will not pretend
here that it works.

---

## What it costs

A design with no costs is a sales pitch, and this is not one. These are the
trade-offs I can already see, before building anything.

Exactly-once processing, where each event affects state one time and no more,
would cost latency, because the system has to coordinate to guarantee it. The
cheaper alternative is at-least-once processing, where an event may arrive twice.
That is safe only if every update is an idempotent upsert: applying the same
event again leaves the record unchanged. Choosing between them is a decision
per flow, not a global setting.

Serving shared state would not remove local caches. A hot path that needs an
answer in a very short time may keep a local copy, and that is acceptable if it
is a declared cache rather than a hidden second source of truth. A shared view
also becomes a contract. If its shape changes, every reader is affected, so the
views need versions and a period in which old and new both exist.

History would land in the analytical plane with some lag, and the target for
that lag is a number I would have to set from measurement, not assume. For
questions about years, a modest lag is fine. For a question that wants the last
ten seconds, the analytical plane is the wrong place, and the live view is the
right one. Retention and replay
are their own design problem: how long events stay on the spine, what it takes
to rebuild a view from them, and what happens to a view when its rules change.

---

## Against two smaller designs

This section is analysis on paper, not a result: I have not built any of this. Take
one need: which loans are overdue, for which members, right now, and how has
that changed over the year. Three designs could answer it. In the smallest,
each application keeps its own database and publishes changes through an outbox
to whoever asks. In the second, one job recomputes the overdue view every few
minutes from the source systems. The third is the Data Spine as described here.

| | Outbox per application | Refreshed shared view | Data Spine |
|---|---|---|---|
| Freshness | as fresh as each consumer's own join | one refresh interval behind | would follow each event |
| Late or duplicate event | each consumer dedupes and reorders | corrected at the next run | needs idempotent upserts |
| Change of rule | every consumer rebuilds alone | edit one job, rerun | new version, replay |
| Recovery | each consumer resyncs | rerun the job | replay, if events were kept |
| Moving parts | few at first, more per consumer | one job, one store | streams, contracts, state, landing |
| Consumers two and three | each writes its own join | read the view | read a view or stream |

Take a return recorded after the overdue notice went out. In the outbox design
the notice service and the desk screen each see the return when they see it,
and each must cope on its own. In the refreshed view the next run simply gets
it right, but the notice already sent was based on the stale answer. In the
Data Spine the return would update the view at once, and a consumer reading
the stream could send a correction, though only if someone writes that rule.
No design unsends a notice. A duplicated event is harmless in the second
design, because it recomputes from source, and would be harmless in the third
only if every update is idempotent.

Now the library redefines "overdue". In the first design every consumer edits
its own logic and rebuilds its own state. In the second the owner edits one
job and waits for a run. In the third the owner would publish a new version of
the definition and replay retained events to rebuild the view, which is the
step I understand least. Recovery after an outage follows the same pattern: a
resync per consumer, a rerun, or a replay whose length depends on how much was
kept.

The smaller designs win when there are few consumers, when minutes of
staleness are tolerable, when one team owns everything, and when the rules
rarely change. For a small library, the first or second design is the right
answer and the Data Spine is too much: it adds the most parts to operate for
a problem that does not need them.

Four conditions would tip it the other way. Many consumers want the same
facts, so the join is written once instead of many times. Agents act on current
state, so a view that is minutes old is a wrong answer and not an
inconvenience. Several teams would otherwise each rebuild the same derived
state. And the rules change often enough that rebuilding by hand is the main
cost.

This is reasoning, not measurement. Before defending the larger design to a
sceptic I would need three numbers. First, the staleness the consumers can
actually tolerate, per consumer, since that decides whether a refreshed view is
enough. Second, the number of consumers at which a shared view pays for its
own operation. Third, the cost of a full rebuild after a rule change, in time
and in effort, for each design.

---

## What I'm learning in the lab

**This design does not run in my lab yet.** What I have is reasoning, and what
the rest of my lab has taught me about similar problems. What follows is what I
have not proven.

- **Latency and the cost of the guarantee.** I do not know what exactly-once
  costs in practice for the flows I would care about. I have an argument, not a
  measurement.
- **Where the line sits between a shared view and local state.** My instinct is
  that applications should keep only their own logic and read shared state. In
  practice some state belongs to one application and should stay there. I do
  not yet know the rule that separates the two, and I suspect it will be
  settled case by case.
- **Where the serving layer runs.** Close to the data, close to the
  consumers, or in the corridor itself? Each answer moves the latency, the
  failure modes and the place where access is checked.
- **How long history stays replayable.** Replay is only as good as what was
  kept. Keeping everything is expensive and keeping little makes rebuilds
  impossible.
- **The comparison is on paper only.** The section above reasons about two
  smaller designs. It measures nothing, and the three numbers it names are
  still unknown.
- **The meaning layer.** I believe agents need it. I have not shown that it
  makes them more accurate, and I would not claim it until I can compare the
  same questions with and without it.

---

## Where this goes

If the design holds, applications would get thinner. They would read a shared
view, keep the logic that is genuinely theirs, and stop carrying their own copy
of the estate's state. [Thin Applications](15-thin-applications.md) is about
that side of it: what an application becomes when the data is not its job.

The Data Spine sits inside the platform block of the map I draw in
[Four Blocks](14-four-blocks.md), served through the same corridor as
everything else an agent touches. It would be one more place where a fact is
published once, with a named owner.

The next step is not more drawing. It is to take one small domain, publish its
silver, keep one view current, run it beside a smaller baseline, and measure
what the costs in this essay actually amount to.
