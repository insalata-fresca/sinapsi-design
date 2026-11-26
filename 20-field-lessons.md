# Field Lessons: What Running It Taught Me

*An essay from a personal engineering lab: the thinking, not the tooling.*

Most of the other essays in this set are arguments. I reasoned my way to a
design, wrote down why, and then built some of it. This one is different. It
is the list of things the running system taught me that I would not have
reached by reasoning, each with what I changed because of it.

I trust these more than the arguments, for a plain reason. An argument can be
wrong and still feel good. A surprise from a running system cannot be argued
with. It happened, and my belief was the thing that had to move. In every
lesson below I held a belief that was sensible, even well documented, and the
system showed me it was false. What I kept is the habit that came out of it.

---

## A register proves shape, not completeness

I keep a register of what runs in my lab: every container, service, appliance
and installed program gets a row with what it is, which update lane it belongs
to, and how it is kept current. I believed that having the register meant I
knew what I was running.

Then I counted what was actually running, host by host, and compared. A good
share of it was third-party software that nobody was updating. Some of it sat
on floating versions, so what ran today was not what ran last month and I had
no record of the difference. A few pieces were on runtimes that had fallen out
of support. None of it was watched, because none of it was in a lane. It had
arrived one convenient install at a time.

My first belief was wrong in a specific way. I had a check, and the check
passed. It proved the register was well formed: every row had its fields,
every host was covered, the version file and the register agreed with each
other. What it could not prove was that the register was *complete*. A check
can only examine what it is shown. A thing that runs and has no row is exactly
the thing the check never sees.

What I changed has three parts. A new thing gets its row in the same change
that creates it, so the register and the world move together instead of the
register trailing behind. Removing a thing removes its row, because a stale row
is the same lie pointed the other way. And a morning report names what runs
with no row.

The report is the part I have to be honest about. It sees only part of the
fleet. It reads the container list on the hosts where that read is wired up,
and it truncates long lists. A program installed outside a container is
invisible to it. So the first two habits carry most of the weight, and the
report is a safety net with holes I can name. The rule that states this is
labelled partly mechanised and partly honour system, which is the labelling
discipline from [Honest Labels](18-honest-labels.md) applied to my own
register.

---

## Rarely used is not dead

I once audited my own repository for things that looked dead: roles nobody
called, templates nobody ran, scripts with no recent edits. I made a list of
removal candidates and then, before deleting anything, tried to refute each
claim by finding evidence of use.

About two thirds of the "this is dead" claims did not survive. That is my own
audit on my own repository, not a benchmark, and I would not generalise the
number. But the shape was clear enough to change how I work.

My first belief was that the absence of recent activity is evidence of
absence. It is not. A yearly certificate rotation is rare and load-bearing: it
runs once a year, so for eleven months it looks abandoned. A recovery path for
the day the platform itself is down is rarer still, and when it matters, it is
the only path there is. Both would have been deleted by anyone reasoning from
"nobody touches this."

The habit that came out of it is that deletion needs positive evidence. Before
removing something I ask four things. Has it run, and when? Is it referenced by
anything else? Is it the only path to some capability? Is it break-glass, a
thing meant to be used only when everything else has failed? An unanswered
question counts as a no, and a no means keep it.

The default is to disable first and delete later. Disabling is reversible and
shows me what breaks. Deleting is a change like any other, and it also has side
effects: a container that is gone but leaves its address reservation behind has
only half-left. Removal includes tearing down what the thing owned, and
verifying that it is gone.

---

## A green pipeline proves a job exited zero

For a long time I read a green pipeline as "it worked." The deploy ran, every
task passed, the colour said success, and I moved on.

The colour says one thing: the job exited with status zero. Whether the host is
in the state I meant is a separate question, and the pipeline did not ask it.
A task can succeed at writing a file and say nothing about whether the service
that reads the file came back. I learned this from a service that can refuse
to start. After a configuration change, the restart command returned quietly.
The daemon had aborted on a bad line a moment later, and nothing reported it.
The pipeline was green and the service was down.

So success is now verified on the host or on the event bus, never on the
pipeline's colour. For anything that can refuse to start, the sequence has
three steps. Validate the configuration with the service's own test mode.
Restart. Then assert it is alive: the process exists, the port is listening,
and one real probe gets a real answer. The probe matters most. A process can be
alive and a port can be open while the thing is serving nothing useful.

The sharper half of this lesson is about partial recovery. I used to think the
dangerous outcome was total failure, because total failure is loud. It is not.
Total failure gets noticed within minutes. Partial recovery is worse. If one
address family answers while the other is dead, or a healthy backend sits
behind a dead frontend, every signal I glance at looks fine. I check the
neighbour that is healthy and conclude the service is healthy. So I assert the
service I changed, not something near it.

After an outage there is a second sweep. Some container runtimes capture the
resolver configuration when a container starts and never read it again. A
container that started in the middle of the outage keeps the broken snapshot
long after the network is repaired. I now restart everything that started
inside the outage window, because it will not heal itself.

This is a place where the lab is only partly mechanised. One route for one kind
of change runs the validate, restart and liveness sequence in code. Everywhere
else it is a habit I have to keep, which is the honest label.

---

## Measure a default before trusting its documentation

One of my tools starts agent sessions in a particular mode. My host
configuration said the mode should be one thing, and the sessions started in
another.

My first belief was that this was a configuration problem on my side, and that
the documentation told me which setting controlled it. So I tried the settings.
I tried a command-line flag on the process that launches the sessions, and I
confirmed it reached the spawned worker and changed nothing. I tried the user
level default and left it in place across the fleet, and it changed nothing. I
tried the highest administrative tier the tool offers, deployed by playbook, and
that changed nothing either. Each attempt was reasonable given what I had read.
Each was measured, not assumed, and each failed.

The control I used to prove the host was correct was a local run in the very
same directory, which did start in the mode I had configured. The host was
right. The mode for sessions created through the service was being assigned
upstream, by the service, before my configuration was consulted.

Some time later it changed back, and nothing on my side had changed. I believe
that because I had the timestamps of the last session in the old mode, the first in
the new one, and the file modification times on the host, and no file had been
touched in between.

Three habits came from this. First, measure the default before trusting what
the documentation says about it. The documentation described the local program,
and the path I was using diverged from it. Second, keep the control where I
own it. My real controls are the gateway, which decides which identity may call which
tool, and the checks that block two things whatever mode a session starts in:
forcing an overwrite of a credential and destroying a protected machine. A starting mode
is a convenience for people, not a security boundary, and I should not have
been asking it to be one. Third, when something regresses, measure before
re-deriving a fix. I do not stack a fourth copy of a setting on top of three
that were already ignored. I check whether the cause is upstream first.

A session's mode is also fixed when it is created, so an old session proves
nothing about the current behaviour. Diagnosing from a long-running session is
diagnosing the past.

---

## A lesson that is not written down is paid for twice

Anything non-obvious that took me real time to work out now gets written down,
in a place the next session will actually find. My working threshold is crude:
if it took more than a few minutes to diagnose and it was not obvious, it goes
in the record of gotchas.

The reason is economic. I do not work alone in a single long conversation. The
sessions that do the work start fresh each time, and the next one has no memory
of what the last one learned. If the lesson lives only in my head, or in a
session that ended, then the next session pays for the same lesson again, and so
do I, because I will have forgotten it too. This is the same argument as in
[Grounding the Agent](02-grounding-the-agent.md) and
[The Knowledge Service](17-the-knowledge-service.md): the record outlives the
session, and the session should be grounded from the record.

What happens to the lessons afterwards is the part I find most useful. A few
of them become rules, and they do so through review, not by my decision at the
time I write them. The register rule and the model of how a starting mode is
actually assigned both began as a note about something that surprised me and
later became a rule with a stated enforcement label. A note is cheap and can be
wrong. A rule has been through a gate. Keeping the two separate stops the
record of gotchas from quietly becoming a pile of unreviewed commandments.
The path from note to rule is the same path described in
[The Decision Trail](12-the-decision-trail.md): it leaves a record of why.

---

## Autonomous maintenance needs lanes

This lesson extends the first one. I have things that update
themselves: unattended patching, scheduled refreshes, nightly jobs. I believed
that automating updates meant the fleet stayed current.

It means the fleet stays current *where the automation reaches*. Something
that runs and is in no update lane is never updated, and nobody notices,
because the absence of an update produces no event. There is no failure to
alert on. The software simply ages in place, and the age only shows up when
something breaks or a vulnerability is announced.

So every item belongs to a lane, and a lane states who or what keeps it
current: the operating system's own patching, a pinned and reviewed version, a
manual cadence I own, or an explicit "not updated, here is why." A floating
version is the clearest case, since it looks like it keeps itself current while
making any given day's contents unknowable. I would rather pin it and move it
deliberately.

Lanes also keep the autonomy graduated, as in
[Four Blocks](14-four-blocks.md). A lane for reversible patches can run
unattended. A lane for stateful services asks first. The lane is where that
decision gets written down, once, instead of being re-argued per package.

---

## What I'm learning in the lab

Some limits, so the lessons are not oversold.

These are lessons from one operator's lab. The fleet is small and I am its
only operator. The numbers I quote, the share of claims my audit refuted for
instance, come from my own audit of my own repository and are not a benchmark.
Someone with a different estate may find a very different proportion.

Several of the fixes are partial. The morning report sees only some hosts. The
liveness sequence is code on one route and habit on the rest. The deletion
checklist is a set of questions I answer on the record, and nothing stops me
skipping them. I label these as honour system because they are, and the point
of [Honest Labels](18-honest-labels.md) is that a rule claiming more
enforcement than it has teaches me to ignore the rules that really bind.

I also cannot prove that the lessons are the right ones. They are the ones the
system forced on me so far, and the lab will find more. A lesson I have not met
yet is by definition not on this list.

What I do not have is a measure of whether writing lessons down reduces how
often I am surprised. It feels as if it does. I have not measured it.

---

## Where this goes

The pattern across all six lessons is the same. I held a belief that a
document, a colour or a passing check supported, and the running system
disagreed. In each case the repair was to move the question to where the truth
lives: the host, the bus, a count of what actually runs, a measurement of the
real default.

That is also why the design essays and this one belong together. The
[self-coded stack](08-the-self-coded-stack.md) and
[documentation that cannot lie](01-documentation-that-cannot-lie.md) are
attempts to make the written word and the running system agree by
construction. This essay is what is left over when they do not, and what I do
about it.

Next I want the gaps I named to shrink: the morning report reading every host,
the liveness sequence running everywhere it should, and a test that fails when
a rule's label claims more than its enforcement delivers. If I get those
working, they will have come from the lab, not from my reasoning, and I expect
the next lessons to arrive from the places they cover.
