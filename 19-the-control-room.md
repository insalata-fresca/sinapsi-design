# The Control Room: One Cockpit, One Door, One Source

*An essay from a personal engineering lab: the thinking, not the tooling.*

I could not tell, from wherever I happened to be, what my agents were doing or
what they were waiting for. That plain annoyance, in my personal lab, is where
this essay starts.

The claim is short. A fleet of agents is only useful if one person can see what
it is doing and answer yes or no from wherever they are. Chat threads do not
give you that. What I built is one cockpit for the person and one gateway for
the agents, with one set of services behind both. "One door" in the title needs
care: people and agents hold separate identities and credentials, both pass the
same gateway to the same shared services, and each is authorised under its own
identity.

---

## The patchwork I was living in

Before there was a control room, I had screens. A terminal for one thing, a
dashboard for another, a forge page for the changes, a chat window for each
session that was still running. Each of them was accurate about its own
corner. None of them agreed with the others about the whole.

The failure showed up in two ways.

The first was that decisions got lost. An agent would stop and ask me
something in a chat. I would be away from the desk, see it hours later, answer
in the thread, and then have no record that the question had been asked or what
I had said, other than the thread itself. A week later nobody, including me,
could say whether the answer had been applied. A decision that lives in a
scroll of messages is not a decision. It is a memory that happens to be
written down.

The second was that I was asked again and again for small things. Restart a
stateless job. Clear a cache. Re-run something that had failed for a boring
reason. Each one was cheap for me to answer and none of them needed me. They
needed a rule that said "this class of action may proceed and will be
logged", which is the graduated autonomy I describe in [Four
Blocks](14-four-blocks.md). Until the rule existed, every small action
reached me, and the one request that really needed my judgement arrived
looking just like the others. Being asked too often is not a safe default. It
trains you to approve without reading.

Underneath both was a third problem: each tool described the system a little
differently. The dashboard's idea of what existed did not match the forge's,
and neither matched what an agent believed after reading its own notes. When
three views disagree, you spend your attention reconciling them instead of
deciding.

---

## Three parts

The control room is an application on top of the platform, phone first. It has
three parts, and I will describe what each one is for before saying how it
works.

### Now

"Now" is a decision inbox. Anything an agent cannot decide alone lands there
as a card. The card carries its scope (what this touches), its evidence (what
the agent saw and what a separate review session said, if one looked), and two
answers: approve, or not yet. Nothing else is on the card, because nothing
else is needed to answer.

Two properties matter more than the layout, and "applied once" hides three
separate things.

The first is **recording** the approval: a typed decision, with the person who
gave it. That part is a record, and it can explain a decision later. The second
is **authorising one particular request** with it: the approval names the exact
thing the card described, and nothing else. The third is **consuming** that
authorisation so it cannot be used again. In a recorded test walk, a second
answer to the same question was refused by the record. Single application of an
approval is enforced for a short list of gateway commands: the approval lets each
one run at most once. I have not verified it everywhere.

The design should handle three cases, and I have not shown that it does. If the
target changes after approval, the approval should no longer match and the
request should go back to the inbox. If the approval expires, it should be
refused, not quietly honoured. If execution retries, the retry should find the
authorisation already consumed, or be safe to repeat. An approval record can
explain a decision afterwards and still leave a duplicate or stale application
possible. A record is not a lock.

This is the same idea as the [decision trail](12-the-decision-trail.md), seen
from the human end: the trail records why the system let something happen, and
the inbox is where one of the reasons is produced.

Green actions appear in Now too, but as a line of history, not as a question.
The agent proceeded, it was logged, here is what it did. What counts as green is
a judgement written down, not something code classifies. I want to see that
the small things are happening. I do not want to be asked about them.

### Work

"Work" shows missions. Each one has an owner (the role doing it), a status
(running, in review, done) and the change that did it. That last field is the
important one. A mission that says "done" with no change attached is a claim.
A mission that says "done" and links to the reviewed change is a fact I can
open.

This is the [mission](09-missions-not-chats.md) idea given a screen. The
mission was already a bounded unit with a front door and a back door. Work
makes the back door visible: what came out, who checked it, and whether it
landed. I stopped needing to ask a session for a status update, because the answer
is a list I can read on a phone in a queue.

### Map

"Map" is a read-only service that knows how the parts connect: which service
depends on which, what a change would touch, what exists at all. It follows a
merge by itself within about a minute. Nobody updates it by hand, and nobody
is asked to remember to. A change lands in git, the map notices, and the
picture moves.

The reason it is read-only is deliberate. A map that can be edited from the
cockpit is a second source of truth that will drift from the first. The
connections are derived from the governed records in git, so the only way to
change the map is to change what it describes. This is the same bargain as in
[Documentation That Cannot Lie](01-documentation-that-cannot-lie.md): a
picture that is generated from the thing cannot disagree with the thing for
long.

---

## Served once, consumed twice

The three parts are one half of the design. The other half is who reads them.

The cockpit is not the only consumer. Agents need the same facts: what is
waiting, what is running, how the parts connect. In an earlier arrangement
they got those facts from their own notes or from a different endpoint than
the one behind my screen, and that is where the disagreement started.

So there is one set of services, and two kinds of consumer with separate
identities and credentials. The cockpit reads decisions, missions and the map
through the gateway under the person's identity. An agent reads the same
services through the same gateway, as typed tool calls, under its own identity
and never a borrowed one. Whether an identity may call a tool is enforced
there, and so is the check on what a command does. Whether a person must be
asked is enforced only for a short list of commands. A person
gets a screen. An agent gets a tool result. The facts behind both are the same
records.

The shape is the one I argue for in [Thin Applications](15-thin-applications.md):
the control room holds almost no state of its own. It renders what the
services serve and keeps only its own presentation logic. That is also why a
second consumer is cheap. An agent calling a tool is not a new integration. It
is a different reader of something that already exists.

Having two consumers on one source invites a check, and I wrote one. The
same-answer check takes a question it has been wired for, asks it the way the
cockpit does and the way an agent does, and compares what comes back. For the
comparison to mean anything, the two callers must hold equivalent permissions,
the data must be the same version or fall inside a stated freshness window, and
structured results are compared after normalisation. A difference caused by
redaction or scope can be correct, so access control and consistency are
different properties, and the check tests only the second. It runs on demand,
and so far it has reported a match. When a difference does appear, the screen
and the agent are no longer describing one system, and I would rather learn
that from a report than from acting on the wrong one.

I want this to run continuously, for the reasons in
[Continuous Trust](13-continuous-trust.md). A comparison run once, or only when
I remember, tells me nothing about next month.

---

## How it got built, as lessons

I did not design this well on the first attempt. The way it got built taught
me more than the design did.

**My first version showed the data but was not browsable, and I rejected it.**
Everything it needed was on the screen and I could not get anywhere. I had
asked for the data and received the data. What I needed was to move from a
card to its evidence, from a mission to its change, from a service to what
depends on it. A screen that displays facts without letting me follow them is
a report, and I already had reports.

**The design was drawn as one page with the screens in it, and accepted with
conditions before anything major was built.** Not a description of the
screens, the screens themselves, on one sheet, with the single door and the
single source underneath. Looking at it whole, I could say yes, and I could
say yes if, and write the conditions down. That cost an afternoon. Rebuilding
the wrong thing would have cost much more. This is the habit from
[Journey-First Design](05-journey-first-design.md): model the person and the
journey first, then derive the screens, then criticise them.

**A screen counts as done only after a real rendering has been looked at on a
phone.** Not a build that succeeded, not a stylesheet that was emitted. A
real rendering, on the size of screen I will actually use, looked at by a
reviewer. A green build proves a job exited zero. It says nothing about
whether the card's two answers fit under my thumb.

**The session that builds a change is not supposed to merge it.** It is the same
separation of duties as everywhere else in the lab, and it is a rule, not a
mechanism. The builder finishes and hands over, a separate review session
looks, and a different role merges. There is one human operator, so "different"
means a different session or model, not a different accountable person. The
control room is the place where I most want to skip the rule because it is small
and mine.

**Ask a person only when a step cannot proceed without them, once, bundled.**
This is the rule for the agents that build the thing, and it is the rule the
thing enforces on its own users. If a build needs three answers from me, it
asks all three together, at the point it truly cannot continue, and not as a
trickle of questions across the day. The inbox is built around the same
discipline: one card, one decision, no re-asking.

**Examples in a design must reflect the real state when it is drawn.** The
one-page design had illustrative cards in it. Some of them described a state
that was already out of date by the time I read them, and I nearly approved a
layout around a situation that no longer existed. Now the examples in a design
are checked against the real state on the day they are drawn, or marked
plainly as invented.

---

## What is deliberately out

Three things are missing on purpose.

I do not operate chat sessions inside the cockpit. The pull is real: the
screen is right there, why not type into a session from it. But that
rebuilds the thread-shaped problem inside the new tool. Missions are bounded
and return results. A live chat in the cockpit would bring back the open-ended
conversation that the mission model exists to avoid.

There is no workflow engine. The cockpit does not define processes, route
tasks or hold a state machine of its own. Work is done by missions and
governed by the rules in git. A workflow engine in the control room would be a
second place where the rules live.

There are no generic edit screens. No form that lets me change any record
from the phone. Inspect first: the cockpit is for seeing and for answering.
Deciding happens in the inbox, as a card with evidence, and everything that
changes the system goes through the governed path that the decision unlocks.
A generic edit screen is a way around that path, and a convenient one is the
most dangerous kind.

---

## A design: an approval that can be used once

This section is a design. Part of it has run since 22 December 2026, for a short
list of gateway commands: an approval covers the exact text, expires, and lets
each command run at most once. I have not verified it everywhere.

An approval would be a grant with five parts: who approved it, which agent
identity may use it, the exact target and action (kept as a digest of the
request), an expiry, and a single-use marker. The gateway would consume the grant,
not the agent. When a request matched, the gateway would mark the grant used in the
same step in which it lets the call through, so a retry finds no grant.

The three hard cases then have fixed outcomes. If the target changed after
approval, the digest would no longer match, the call would be refused and a new
card would be
opened. If the approval expired, the call would be refused and a new card opened.
If execution failed halfway, the grant would be spent anyway. The outcome record
would show the partial change, and a retry would need a new approval. That last outcome is
deliberate: a half-finished action is exactly the case where I want a person to
look again, not a machine to try once more under an old yes.

The cost is more cards. Whenever the world moves between the question and the
act, I am asked again. That is the price of an approval that means one thing.
I would rather answer a repeated card than discover that one answer had quietly
authorised something I never saw.

Today the part named at the top of this section exists, for those commands. In a
live test on 22 December, a listed command without approval was refused, two
approved commands ran once each, and a repeat was refused. The approval service changed the next day, and as of 24 December
the new one had not run a listed command yet. The rest is a design, and the
stale-target, expiry and partial-failure cases are the tests it would have to
pass.

---

## A design: checking the same answer all the time

This is also a design only. Today the same-answer check runs on demand.

The first change is when it runs: on a schedule, and after every change to
either side, the cockpit's read path or the agent's tool.

The second is that the covered set is declared. It is a list of questions, and
each entry names the permission level and the freshness window under which the
two answers must match. A question not on the list is visibly not covered,
instead of silently assumed fine.

The third is that a difference is classified before it alarms. A difference explained by scope or redaction would be expected. A difference explained by
freshness means wait and check again. Only an unexplained difference raises an
alarm.

The fourth is that the check must be able to fail visibly. Every pass would include a
test question with a deliberately planted difference. A pass that does not catch
the planted difference is itself an alarm, because it means the check can no
longer see.

The fifth is that silence is a signal. If the check has not run within its
window, that alarms too, for the reason given in
[The Decision Trail](12-the-decision-trail.md): an absent record has to be
noticed, not read as good news.

None of this runs. Whether the classification stays honest under real traffic
is unproven.

---

## What I'm learning in the lab

There is one operator. The control room is built for one person on a phone. I
have not tested what it looks like with several people answering the same
inbox, where questions of who owns a card, and what happens when two answers
collide, would become real.

The same-answer check covers what it has been wired to. It compares the
questions I have connected it to. A question nobody connected is a question
where the screen and an agent could disagree without anyone being told. The
check proves agreement on the covered set, not agreement everywhere.

Sign-in and exposure were hardened after first use, not before. I started with
a cockpit that worked and then tightened who could reach it and how. I would
do that in the other order now, but I did not, and I say so because the
sequence is part of the evidence. A tool that I found useful early was a tool
I was tempted to leave loose.

The Map is only as good as the records it derives from. If something runs and
nobody registered it, the Map will not show it. That is the same lesson as
the census: a register proves shape, not completeness.

---

## Where this goes

The next step is widening the same-answer check so that it covers more of the
questions the cockpit and the agents both ask, and running it continuously
instead of on demand. The harder step is taking single use of an approval beyond
the short list of gateway commands, and testing the stale-target, expiry and
retry cases above on purpose. After that, I want to see whether the inbox holds
up when the decisions are not mine alone.

The structure is the part I am surest of: a cockpit for the person, a gateway
every agent call crosses, and one set of services behind both. The cases above
are still open.
