# Documentation That Cannot Lie

*An essay from a personal engineering lab: the thinking, not the tooling.*

In my lab I keep a rule I learned the expensive way: **a document that is
maintained by hand is a document that is already wrong.** Not maybe wrong.
Wrong on a schedule, with a half-life, drifting a little further from the
system it describes every time someone changes the system and forgets to
change the prose. The danger isn't that the doc is wrong. Everyone knows
docs go stale. The danger is that it is *confidently* wrong, formatted
identically to when it was right, with no marker telling you which sentence
you can still trust.

This essay is about how I came to stop writing documentation as prose and
start *deriving* it from the running system, and why, once you do, a whole
class of "the docs lied to me" failures simply stops being possible.

---

## The drift problem, stated precisely

Picture a small fleet of services I run for myself. Somewhere there's a file
that says, for one of them: *"trusts the internal certificate authority; runs
the nightly compaction job; environment carries the database URL and the queue
credential."* The day I wrote that line, every clause was true.

Then time passes. I pull the CA trust during a debugging session. A nightly
job gets disabled because it was thrashing the disk. A credential gets added.
None of those changes routes through the document; they route through the live
system, which is the whole point of them. The file now contains three lies,
and it looks exactly as authoritative as the day it was honest.

The failure that finally convinced me wasn't slow drift. It was a *cleanup
pass*, one afternoon of touching several services, that left half a dozen
state files describing a world that no longer existed. The next time I read
one to make a decision, I made the decision against fiction.

I tried the obvious patches first, and each is a tempting wrong turn:

- **Nag the author** after an edit: "you touched this, update the doc." It
  rests on compliance, and it is blind to any change made *outside* the
  authoring surface: by hand, by a scheduled job, by another person.
- **Gate the change:** "edit the service, you must edit its doc in the same
  change-set." This catches the half that flows through reviewed code. It is
  structurally blind to live-only actions: a credential rotated through an
  API, a job disabled on the box, a one-off fix typed at a prompt. Those
  never appear in a diff, so the gate never sees them.
- **Reconcile periodically:** a job that scans live state and rewrites the
  docs. This works, but on a slow loop, and it inverts cause and effect: the
  doc becomes a guess a later job confirms or denies, rather than a fact.

Each patch treats the symptom. None touches the cause: **the document and the
system are two separate sources of truth, and no law of physics keeps them
equal.**

---

## Events as the source of truth

The move that dissolves the problem is to refuse to have two sources of truth.
Pick one, and it cannot be the prose, because prose doesn't *do* anything, it
describes. The thing that changes the world is the action. So make the
**record of actions** the source of truth, and make the prose a *function* of
that record.

Concretely: every meaningful mutation emits an **event** onto a durable,
append-only log. "Certificate trust removed." "Compaction job disabled."
"Credential added to environment." The log is ordered, retained, replayable,
and append-only. History is never rewritten, only extended. It is, in the
most literal sense, what happened.

```
   actions in the world
          │  emit
          ▼
  ┌─────────────────────────────┐
  │  append-only event log       │   ← the single source of truth
  │  (ordered, retained, replay) │
  └─────────────────────────────┘
          │  subscribed by
          ▼
   materialisers  ──►  documents (a rendered VIEW of the log)
```

This is event sourcing pointed at documentation instead of application state,
and the payoff is the same: the log is the truth, everything else is a *view*
you can throw away and rebuild. Delete every generated doc, replay the log,
and the docs come back byte-identical and current. They were never the asset.
The log was.

The thing I had to internalise is that this only works if the log is
**complete**. An event log with holes is worse than honest prose: it carries
the authority of a system of record while quietly omitting things. Which
leads directly to the one rule that holds the whole design together.

---

## "If it wasn't emitted, it didn't happen"

This is a working rule in my lab, not a guarantee, and the slogan is only
true from the document's point of view. **A change that emitted no event does
not appear in the generated docs.** The materialiser won't show it and the
next reader won't see it. The change itself still happened. What turns the
slogan into a discipline is that I treat the missing event as a defect, go
back and fix the emission, and do not patch the prose, because the
alternative is to reintroduce the exact drift I was trying to kill.

It sounds harsh. It is, deliberately. It converts "remember to update the
doc", a soft, forgettable, second thing, into "remember to emit the event,"
which is the *same* action as doing the work, if you build it right. You don't
ask a human to mirror reality into prose after the fact. You ask the *action
itself* to announce what it did, once, at the moment it did it.

And it gives a clean contract for the gap I kept tripping over: changes made
outside the authoring surface. The rule doesn't say "the agent must emit." It
says "the change must be on the log." So you build *two* kinds of producer.
**Active producers:** the tools that make changes emit on success; the tool
that rotates a credential publishes "credential rotated" the moment it
returns. **Observers:** a daemon that watches the live system itself (config
files, scheduled jobs, trust stores) and emits a delta when reality shifts
under it, no matter who moved it; a change typed by hand at 2 a.m. still lands
on the log, because the observer saw the file change.

Between the two, the log should converge on completeness from both
directions: what the tools *did*, and what the system *is*. The aim is to
leave no path to a real change that doesn't cross the log. I should be exact
about how far that goes. Where the
active producers and the observer are code, emission is enforced by code. Where
it is only a rule that I or an agent must publish an event after a change, it is
on the honour system: nothing checks that the event was sent, only that the
materialiser consumes the ones that were. Both kinds exist in my lab, and I
would rather the document say which is which than let the slogan imply a
guarantee it has not earned. Labelling every rule that way is the subject of
[Honest Labels](18-honest-labels.md).

---

## Machine-rendered regions, human commentary

A pure event-sourced document has one practical problem: not everything worth
saying is an event. Design rationale, future plans, the carve-out you want the
next reader to know. None of that lives on the log, and it shouldn't. It's
judgement, not fact. So the document splits into two kinds of region, and the
split is explicit in the file itself:

```
<!-- generated: current-state region. Do not edit by hand: overwritten. -->
  trust store: internal CA present
  scheduled jobs: nightly-compaction (disabled 2 days ago)
  environment keys: DATABASE_URL, QUEUE_CREDENTIAL  (values redacted)
<!-- /generated -->

<!-- human -->
  Compaction is off on purpose: it was thrashing the disk under the new
  retention policy. Re-enable only after the index is rebuilt. Revisit
  next quarter.
<!-- /human -->
```

The **generated** region is rendered from the log on every pass and is
*hostile to hand-editing*: anything you type there is overwritten next
cycle, and that's the feature, not a bug. It is incapable of drifting,
because it isn't authored; it's computed.

The **human** region is preserved verbatim, forever, untouched by the
machine. It's where judgement, intent, and "here be dragons" live.

This division is the whole ergonomic trick. The reader gets, in one file,
*both* a fact-block they can trust absolutely because it is a function of what
happened, *and* a commentary-block they read the way they read any human
writing, as opinion, dated, fallible. The two never contaminate each other.
You stop wondering "is this sentence current?" because the file tells you,
structurally, which sentences are computed and which are claimed.

One discipline makes this hold: secrets never enter the generated region. The
observer redacts anything that looks like a credential before it emits (key
names survive, values become a placeholder) because a region rendered into a
committed file must be safe to commit, always, with no human in the path to
catch a leak. A view of the truth that can't be shared isn't much of a view.

---

## Self-policing: the detector that reads your claims back to you

The event-sourced *state* docs solved drift for things the machine renders.
But there's a second, sneakier class of document: the ones humans still write
to declare progress: the status note, the "stage two is live" line, the "I
shipped it" claim. These can't be fully machine-generated; they're assertions
a person is making about the world. But they *can* be checked, and the check
is the most satisfying part of the whole design.

First, what it is. The detector is an advisory check that looks for a known
set of claim patterns and a matching event. It does not prove a claim true. A
matching start event does not prove the thing is alive now, only that it once
started. And it cannot find facts nobody registered.

The idea: when a human writes a claim of fact into a document, *"the migration
job is live in staging,"* *"change #412 is merged,"* *"a snapshot was taken
before the cutover"*, a detector parses it and asks the log one question:
**is there an event that backs this?** A "job is live" claim should have a
matching "job started" event; a "merged" claim, a matching merge event; a
"snapshot taken" claim, a matching snapshot event.

If the backing event exists, the detector stays silent. That means only that
an event of the right kind was found, not that the claim is true now: there is
nothing to say. If it *doesn't* exist within a grace window, the detector files the claim
to a drift log, plainly:

```
  claim:   "migration job live in staging"
  backing: expected a job-started event for staging (none found)
  status:  unverified after grace period
```

Note what this is and isn't. It is **not** a gate: it does not block the
edit, fail the build, or stop the merge. It is advisory: a standing automated
second reader whose entire job is to notice when the prose has run ahead of
reality. Most "the doc lied" stories are really the same story: *someone
wrote down an intention as if it were an outcome.* The detector catches
exactly that gap: the moment a wish gets recorded in the past tense.

I kept it advisory and ruleset-driven. The rules grow organically: each new
shape of unbacked claim becomes one more small pattern the detector knows. The
first version knew a handful, and that was enough to start catching myself,
which is the only test that matters: a self-policing doc system has to police
*its own author*, and the author is me.

The detector finds claims that have no evidence behind them. It cannot find
what nobody wrote down. A register of what runs proves that its entries are
well formed, not that it is complete, and a thing that was never added to it
is invisible to both the register and the detector. I met this in practice
when a census turned up software that no process was keeping up to date, and
[Field Lessons](20-field-lessons.md) tells that story.

---

## Concurrency: many writers, one truth

There's a wrinkle that only appears once more than one editor, human or
automated, can touch the same documents at once. I run several working copies
in parallel, and nothing ruins an event-sourced design faster than two of them
silently clobbering each other's human-region edits. The truth log stays
consistent; the *authoring* of the commentary is not, unless you make it so.

I solved this the lightweight way, matching the rest of the philosophy:
**advisory locks with a heartbeat, not hard mutual exclusion.** When a session
starts editing a document, it emits a short-lived "I'm editing this" event
with a time-to-live of a few minutes, refreshed while it works. Other sessions
see, before they start, that someone holds the active edit, and coordinate
rather than collide. If a session crashes, its lock simply expires; there is
no stuck lock to clear, no janitor, nothing to unwedge at 3 a.m.

It's a heartbeat and not a mutex for the same reason the drift detector is
advisory and not a gate: **I am building signals, not walls.** A wall I'll
route around the first time it's inconvenient; a signal I'll heed because
heeding it is cheaper than the collision it warns me about. The whole system
is calibrated to make the honest path the easy path, never to make the easy
path impossible, because a control you disable in frustration protects
nothing.

---

## What I'm learning in the lab

A few honest things, from building this rather than admiring it:

- **The slogan was the hard part, not the plumbing.** Wiring a log to a
  renderer is an afternoon. *Believing* "if it wasn't emitted, it didn't
  happen" and going back to fix an emission instead of patching the doc
  "this once" is a habit I'm still building. Every "just this once" is a
  hole in the log.
- **Completeness is everything and it's invisible.** A log with 95% of
  changes feels identical to a complete one, until the missing 5% is the
  thing you needed. The observer daemon earns its keep precisely on the
  changes I'd never have thought to emit by hand.
- **Redaction has to be the default, not a step.** "Render the truth" and
  "render the *shareable* truth" are different requirements, and the gap
  between them is where leaks live. Redact at the source, before the event,
  so there's no unsafe state to mishandle downstream.
- **The detector mostly catches *me*.** I built it imagining it would police
  some future careless contributor. In practice it has repeatedly caught me
  writing "it's live" while it was merely "it's built." A system that only
  catches other people isn't honest; it's flattering.
- **Advisory beat mandatory every time.** Each place I was tempted to add a
  hard gate, the advisory version got *used* and the hard version would have
  been disabled. The drift log, not a failing build, is what made me fix
  things, because it informed me without insulting me.
- **"Declared," "observed," and "actual" are three different truths, and
  confusing them is its own drift.** The repo says what I *intend*; the event log
  says what the system *observed*; the live system is what's *actually* true right
  now. They're supposed to agree, and when they don't the live system wins, but
  the discipline is to name *which* truth you're reading. Half my worst "the doc
  is wrong" moments were really "I read the intended state as the actual one."
  Divergence between the three isn't a bug to paper over; it's a signal to
  classify.

---

## Where this goes

Most documentation rot is not a discipline problem, and I no longer believe
it can be solved by trying harder to keep docs current. It's an *architecture*
problem: I keep two sources of truth and hope humans hold them equal, and
humans reliably don't. The fix isn't more diligence: it's removing the second
source of truth entirely, letting the prose *descend* from the record of what
happened, so that being current isn't a chore anyone performs but a property
the system has by construction.

The frontier I find interesting from here is the reconciliation loop closing
in the other direction: an observer that doesn't just emit when reality
changes, but periodically asserts what reality *is* and emits a correction
when the log and the world have somehow diverged, a system that audits its
own source of truth against the ground it describes. At that point the
document can't lie, the log can't quietly omit, and the only thing left that
can be wrong is the human commentary, exactly as it should be, because that
part was always opinion, and it's labelled as such.

The next concrete step is the reconciliation loop above, run against one
class of document first, with its misses written down. Until it exists, the
generated regions are only as complete as the events that reach the log.
