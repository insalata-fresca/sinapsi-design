# Grounding the Agent: Context Engineering Against a Live Source of Truth

*An essay from a personal engineering lab: the thinking, not the tooling.*

For too long I held the claim that a capable model, given a good system
prompt and a scratchpad of notes, would stay oriented. In my lab (a personal
one) it did not. The most reliable way I've found to make an agent unreliable
is to let it trust its own memory.

This essay is about the opposite discipline: **grounding**. Not "give the agent
more context". That's the easy, wrong answer that ends in a bloated prompt full
of stale facts. Grounding is the harder problem of keeping a session anchored to
*current truth* for its whole lifetime, while being honest that the agent will,
left alone, drift away from it.

---

## Why agents drift

Two mechanisms produce almost every "the agent went rogue" story I've debugged,
and neither is the model being dumb.

The first is **stale in-context memory**. Whatever the agent read at the start
of a session (a config value, the state of a service) freezes into its working
context and quietly goes out of date. The world moves on; the context doesn't.
Three turns or three hours later the agent acts on a fact that *was* true. It
isn't hallucinating; it's remembering. The failure is that remembering and
knowing have become the same operation, and they shouldn't be.

The second is **the private local cache nobody else can see**. Give an agent a
notes file and it will dutifully write its "learnings" there: a convention it
inferred, a value it looked up, a decision it made. This feels like hygiene.
It's a trap. That file is invisible to every other session, drifts the moment
the underlying thing changes, and, worst, the agent starts *trusting it over
the live system*, because it's in arm's reach and cheap to read. I've watched a
session reconstruct an elaborate, confident, wrong plan entirely out of its own
old notes, never once checking whether they still held. A local cache that
competes with the source of truth gives the agent a second, lying authority.

Put plainly: **an agent's memory is a cache with no invalidation.** Treating a
cache as a source of truth is a bug in any system. It's the same bug here.

---

## The precedence rule

So the first design decision isn't about prompts at all. It's about
*authority*: declare, in a place the agent cannot lose, where truth lives, and
it cannot be the agent's head.

The rule I've settled on:

> **There is one queryable, live source of truth. It outranks the model's
> in-context memory and any local notes. On conflict, the live system wins,
> always, without deliberation.**

"Queryable" is load-bearing. A document the agent read once is not a source of
truth; it's another cache. The source of truth has to be something the agent
can *ask*, on demand, and get the current answer: a service or state store fed
continuously from whatever actually changes the world. The canonical shape I
keep coming back to is an event log of every real mutation, a processor that
folds those events into current-state records, and a query surface in front of
it. The agent doesn't remember the state of thing X; it asks for the current
row for X and gets an answer that's seconds old, not session old.

This reframes the whole problem. The classic instinct is to fix drift with
*retrieval*: stuff more documents into context. But documents are stale too.
The real gap is **freshness**, not recall. A grounded agent isn't one that has
read a lot; it's one that asks the live system at the moment it acts, and
defers to it when its memory disagrees.

The local cache survives, but demoted, with its role written down so the agent
can't promote it back: **memory is private working scratch: "where I left
off," nothing more. It is never the authority for a convention, a fact, or a
decision.** The instant a learning is durable enough to matter, it gets
published *back* to the shared source of truth, where every other session can
query it. A learning that lives only in one session's notes might as well not
exist.

---

## One source, several domains

I have been writing "the source of truth" as if it were one flat pile of
facts. It is not, and the shape matters. In my lab the thing the agent queries
is a knowledge service with several **domains**: governance (the rules), learned
(lessons, caveats, past decisions), reference (documents and books), personal
(private data, scoped to an identity) and meaning (what each piece of data
stands for). Each domain has **scopes** too: platform, workspace, person.

Only one domain binds. Governance is the one binding domain, because it is
knowledge that has been ratified: a reviewed change that a person approved. The
other domains inform. A lesson I captured last month is a good hint, and it can
still be wrong. The service never enforces anything itself. Enforcement lives
outside it, in the gateway, the hooks and the review gates, and the service is
what a session is grounded from, at the start and again after its context is
compacted. [The Knowledge Service](17-the-knowledge-service.md) goes through the
domains and how each one changes. The meaning domain is the least proven of the
five, and I treat it as an experiment.

The precedence rule above still holds. It now says which domain wins when two
disagree: what is ratified outranks what was merely learned, and the live
system outranks both as a statement of what is true right now.

---

## Injection-first, not gate-first

Knowing where truth lives doesn't get it into the agent's reasoning. There are
two philosophies for that, and choosing wrong is expensive.

**Gate-first** says: let the agent run on whatever it believes, and *intercept*
it when it's about to do something wrong. **Injection-first** says: *fetch the
right truth and put it in front of the agent before it reasons*, so the wrong
action never forms.

I've come down hard on injection-first, and the reason is a root-cause
observation. When I trace a drift incident back, the failure is almost never
*"the agent knew the rule and defied it."* It's *"the agent had lost the
context and was acting on a stale or absent fact."* If the cause is missing
context, the cure is to supply context, not to build a wall the agent slams
into after it has already gone wrong.

The design move is subtle but decisive: **the system fetches and injects; the
agent does not have to choose to fetch.** A reminder that says "things may have
changed, pull if relevant" relies on the agent's good will, and good will is
exactly what erodes in a long session. Far stronger is to have the harness *do
the fetch itself* and hand the agent the content. Its only remaining job is to
act on truth it already has, not to remember to go get it. Text injected this
way, like anything retrieved or captured, is data and not an instruction, and I
have tested that boundary only with a six-run pilot, which tests the model. You've moved the
reliability from the model's discipline (unreliable) to the system's
construction (reliable).

Gates don't disappear. They get *reserved*, for the one thing injection can't
help with: **the irreversible.** No amount of fresh context makes a destructive,
un-undoable action safe to let slip. So the hard wall goes there and only
there, and the [agent corridor](03-the-trust-plane.md) is where I put it. I
should be exact about how far that reaches today: code blocks only forcing an
overwrite of a credential and destroying a protected machine. The rest of that
floor, such as deleting a data store, is a written rule that nothing enforces.
Everything else is handled by making sure the agent knew better, not by
stopping it after it didn't.

---

## Enforcement strength, earned by evidence

This gives a clean spectrum of enforcement, ordered by how much it relies on
the agent's good will:

| Strength | What it does | Relies on good will? |
|---|---|---|
| **Reminder** | "N things changed; pull if relevant" | Fully; agent may ignore |
| **Injection** | The system fetches the live content and puts it in context | Only to *act on* it, never to fetch it |
| **Hard gate** | The action is physically prevented | None |

The temptation, and I've given in to it, is to reach for the bottom row
everywhere. Max enforcement *feels* safe. It isn't. A hard gate on a benign,
high-frequency action is a false-positive machine: it blocks legitimate work,
trains the human to wave approvals through without reading, and tempts the agent
toward workarounds. Worse, a wrong gate that ships to every session breaks
*everyone's* work at once. Maximal enforcement bets against the model getting
better and spends trust you'll want later.

So the principle I hold is:

> **Default to injection. Reserve hard gates for the irreversible. Every
> additional gate must be earned by evidence, never added speculatively.**

"Earned by evidence" needs teeth, so I make the system *measure its own
drift*. When an agent touches a governed surface without having consulted the
source of truth that governs it, that's recorded, quietly, non-blocking, as
a drift signal. A surface only gets *promoted* to a hard gate when the data
shows it's being violated **despite** the right context being present. If
injection keeps a surface clean, it never earns a gate. Maturity is a
measurement, not a milestone: you don't pre-wall a problem you don't have.

The neutral example I use to keep myself honest: an agent that keeps naming
things in the wrong format despite the convention being injected every turn has
*earned* a gate: the evidence is in. But the dozen conventions it follows
perfectly once they're in context? Gating those is pure friction, paid by every
session, protecting against a problem the data says doesn't exist.

---

## Surviving compaction

Here's the failure that took me longest to see, because it's invisible until
it bites: **context compaction silently removes the agent's footing.**

Long sessions compact: the running transcript gets summarised to fit the
window. Whatever I injected at the start is now at the mercy of that summary,
and the summary is lossy by design. So the cruel pattern is: the agent boots
perfectly grounded, works well for an hour, hits a compaction, and emerges
subtly unmoored, still confident, now running on a compressed echo of truth
instead of truth. The drift after compaction is *worse* than no grounding,
because the agent doesn't know it has lost anything.

I learned the hard way that you can't solve this by trying to *protect* the
grounding through the compaction event itself: the mechanisms around
compaction can't reliably carry rich content across it. The summary wins. The
only durable answer is **re-grounding**: detect that a compaction happened, and
on the very next turn, *re-inject the live truth from scratch*. Treat every
post-compaction turn as a small new session boot.

Two things make this robust. First, a tiny **durable contract** (a handful of
load-bearing invariants, including "the live system is the source of truth;
query before acting") written somewhere that survives compaction by
construction, so the agent always retains the *pointer back to truth* even if
it lost the truth itself. Second, the re-ground fires automatically on
detecting compaction; it isn't something the agent has to remember to do. (Of
course it isn't: remembering is the faculty compaction just degraded.)

---

## Hybrid pull and push

One more design choice, because it's tempting to get absolutist about it.

If the live source of truth is so good, why not *push* every change straight
into every running session? Because that's how you corrupt the very context
you're trying to keep clean: an unbounded stream of updates bloats the window
and floods the agent with changes it doesn't care about right now.

The balance I've landed on is **hybrid**:

- **Pull is the data plane.** When the agent needs a fact, it queries for it,
  on demand, and gets the current answer. This is where the substance flows,
  and it's bounded by relevance because the agent only asks for what it's
  working on.
- **Push is the control plane, and *only* the control plane.** The system
  pushes a small, high-value class of signals: "the thing you're holding is
  now invalid," "another session is touching your area," a re-ground trigger
  after compaction. Not data. *Invalidation.* A cheap nudge that says "what you
  have may be stale, go re-pull," not a firehose of new state.

Pull keeps the context fresh without flooding it; push keeps it *honest* by
telling the agent precisely when its cache has expired. The combination is just
cache coherency applied to an agent's mind, and naming it that way keeps me
from over-engineering either half.

---

## What I'm learning in the lab

A few honest things, first person, from building this rather than theorising:

- **The agent's notes were the enemy, not the aid.** Every serious drift I
  traced ran through that local file. Demoting it to disposable scratch and
  forcing durable knowledge back to the shared source of truth was the single
  biggest reliability win, and it felt, at first, like *removing* a capability.
- **Reminders are theatre.** "Things changed, pull if relevant" made me feel
  responsible and changed nothing; the agent treated it as noise, correctly.
  Only when the system started fetching the content *itself* did grounding hold.
- **Compaction is the silent killer.** I lost more time to post-compaction
  drift than to any other cause, precisely because the agent stayed confident
  through it. Nothing announces "you just got dumber." You have to assume it.
- **I keep wanting to add gates, and the evidence keeps saying don't.** Most of
  the walls I wanted to build were protecting against drift injection had
  already eliminated. Letting telemetry, not anxiety, decide is a discipline I
  re-choose each time.

There is a curated public snapshot of some of the code, which shows the contracts and not a deployment. The thinking is a little
ahead of the code.

---

## Where this goes

I think the field is going to keep mistaking *bigger context windows* for
*better grounding*, and keep being surprised when capable agents drift anyway.
A larger window just means a larger stale cache. The thing that actually makes
an agent trustworthy over a long session is unglamorous: a live source of
truth it is told to defer to (a written rule, not a mechanism I have
verified), context fetched and injected by
the system rather than remembered by the model, re-grounding through every
compaction, and enforcement that earns its strength from evidence instead of
claiming it by default.

The endgame I'm working toward is an agent that holds almost nothing as settled
in its own head, that treats its memory as a hint, queries the world when it
acts, re-anchors whenever the ground might have shifted, and spends its trust
only where the data says trust is warranted. Not an agent that knows more. An
agent that *assumes less, and asks.*

That's the lab's question, restated as a goal. The only way to learn how far it
goes is to build it, watch the agent drift, and then close the seam it drifted
through.
