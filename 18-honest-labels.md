# Honest Labels: A Rule Is Only as Honest as Its Enforcement

*An essay from a personal engineering lab: the thinking, not the tooling.*

One chore in my lab exposed the problem. I read my own operating rules from
top to bottom and, for each rule, asked what would actually happen if someone
broke it.

For too many of them the honest answer was: nothing. The rule said code would
stop you. The code did not exist, or it existed and did less than the sentence
claimed. I had written those sentences myself, and I had believed them.

This essay is about the small habit I built in response. Every rule carries a
label that says how it is enforced, and the label is treated as part of the
rule, not as decoration around it.

---

## How I found it

The rules live as typed records in git, and many of them used to end with a
reassuring phrase: "enforced by a hook", "blocked by the gate". I had never
checked those phrases against the code. When I finally did, three patterns
showed up.

The first was **a rule wider than its guard**. A rule said a guard blocked
changes to three named things. I opened the guard and found it knew about one.
The other two were protected by nothing but the sentence. The guard was real,
it worked, and it was honest about its one case. The rule around it was not.

The second was **a mechanism that existed only on one route**. A rule said a
safety check ran whenever a certain kind of change was made. It did, when the
change went through one particular template. The same change made by hand, or
through the second route I had also documented, skipped the check entirely. The
rule read as universal. The code was a single path.

The third was **a mechanism that did not exist yet**. The rule described a
control I intended to build. Somewhere between drafting and merging, the future
tense had dropped out of the sentence.

None of these was a lie in the sense of intent. They were optimism that had
hardened into text. And none of them showed up as a failure, because a rule
that is not enforced does not break. It just sits there, looking like a rule.

---

## Why an agent makes this worse

A person reading an unenforced rule usually has a background sense of how
seriously the place takes it. They have watched a colleague ignore it, or seen
it quoted in a review. That folk knowledge corrects for the text.

An agent has no such correction. It reads the rules at the start of every
session, fresh, and it acts on them literally. If a rule says "this is blocked
by a hook", the agent reasonably concludes that it does not need to check the
thing itself, because something else will. A false claim of enforcement does not
only fail to protect. It tells the reader that checking is someone else's job.

That is the harm I care about. A missing rule leaves the reader careful,
because the reader knows nobody is watching. A rule falsely labelled as enforced
makes the reader relax, in exactly the place where a second pair of eyes was
needed. The check that would have caught the gap is the one the label talked the
agent out of running.

Sooner or later someone discovers that one "enforced" rule was not. The
conclusion they draw is rarely "that rule was mislabelled". It is "the rules
are decoration". That spreads to the rules that do bite. A rule labelled as
enforced when it is not does more harm than no rule, because it spends the
credibility of the honest ones.

---

## Three labels

So every rule in the lab now carries one of three labels. They are not a
severity scale. They answer one question: when this rule is broken, what
happens?

**Mechanised** means code stops you, and the mechanism is named. A name is the
discipline here. "A hook enforces this" is a claim; "this specific hook, on
these tool calls" is something I can open and read. But a name alone is not
enough. A mechanised label must also state its **honest scope**: the routes it
covers and the ones it does not. "Covers this route only" is a complete and
respectable thing to write. In the rule I started with, the fixed text says what
the guard covers, and then says plainly that the other two things are not
covered, and that an earlier version of the rule had claimed they were. I left
the correction in the text on purpose. It is the most useful sentence in the
rule.

**Reviewed** means a person or an agent gate checks it before it ships. The
discipline is to name who or what reviews. "Reviewed" with no reviewer is just
"honour system" with better manners. If the reviewer is another agent session or a second model, the label says
so. I have one human operator, so a reviewing session gives a second judgement
and not a separately accountable owner. A reviewed rule is only as good as the
gate's independence, so the independence is part of the label. The rule that
the session that built a change does not merge it is itself honour system:
nothing checks it. The same separation of duties runs through [Missions, Not
Chats](09-missions-not-chats.md), and there too it is a written rule.

**Honour system** means nothing enforces it, and the rule says so. This is the
label people avoid, because it feels like an admission. I have come to think it
is the most valuable one. A rule that says "nothing enforces this" does two
things at once. It tells the reader to do the checking themselves. And it tells
me, the author, exactly where my system is thin. The discipline is to say what
would enforce it, even if only in a clause: "this would need a hook on that call
path". An honour-system label with no stated remedy is a shrug.

Each label is falsifiable. I can go and look.

Most real rules are not purely one label. A rule often has a part code covers
and a part it does not, and the temptation is to give the rule the strongest
label that applies to any part. That is how the first pattern above happens.
The line I now write into any rule with a partial mechanism is blunt on
purpose: **the rule is wider than the hook; do not read the tag as full
coverage.** Where a rule has a guarded part and an unguarded part, the guarded
part says what guards it and the rest is marked honour system, in the same
paragraph, so nobody has to scroll.

I now have numbers for two of my own hooks ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)). Fed sample tool calls as
text, the credential hook blocked 5 of 5 calls it should block and passed 5 of 5
it should pass, yet it blocked 0 of 6 other routes to the same damage. The
protected-machine hook blocked 5 of 5 and allowed 4 of 4, and of 4 other routes
it blocked 1. Both do what they say on the routes they know, and the rules they
serve are wider. That is the sentence above, with two data points.

A partial mechanism is also more dangerous to leave unlabelled than a missing
one. A guard that covers one route produces a clean record on that route, and
the clean record reads as evidence that the whole class of change is safe.

---

## Shadow versus enforce

There is a fourth state that does not fit the three labels cleanly, and it is
where I was most careless. A new enforcement layer starts in **shadow**: it
computes its verdict and records it, but it does not block. That is the right
way to introduce a gate, for reasons I wrote about in [The Decision
Trail](12-the-decision-trail.md). The mistake is in how it gets described.

A layer that only observes is not a gate. If a rule says "the command
authoriser blocks this" and the authoriser is in shadow, the rule is false
today, however true it will be later. My own command check was in shadow until
18 December 2026, when it began to enforce. In the lab, I now label a shadow layer as
what it is: it observes, it does not stop anything, and the rule that leans on
it is honour system until the layer enforces. I add a line that tells the
reader the practical consequence, which is that nothing mechanically stops them
and they should act as if something did. The absence of a gate is not
permission.

Here is how that sorts out in my lab today, because the essay would be
decoration if I only gave the scheme. The gateway decides which identity may
call which tool, checks what a command does before it runs, and denies known
secret paths: those are mechanised. The scope belongs to the label, so: the
command check is strict, home-made and not independently attack tested, and the
secret-path denial is a heuristic. Two hooks block forcing an overwrite of a credential and destroying a protected
machine: mechanised, and that is only the mechanised part of the red floor.
My approval is mechanised for a short list of gateway commands: it covers the
exact text, expires, and lets each command run at most once. The approval service
changed on 23 December 2026, and as of 24 December the new one had not run a
listed command yet. Beyond that list, the layer that decides whether a person
must be asked is in shadow. The grading of work by blast radius into green, yellow and red is
honour system, as is the rest of the red floor, the rule that code lands
through a reviewed pull request, and the rule that a person approves a change
to the rules, since nothing binds that approval to the exact revision that
merges. Emitting an event after a change is mechanised where a wrapper does it
and honour system everywhere else.

The second half of the discipline is a clock. Shadow mode with no date is the
comfortable corner where a layer can exist without anyone standing behind it. So
a shadow layer gets a review date, and at that date there are exactly three
outcomes: enforce, narrow, or re-ratify. Re-ratify is a real option, and it
means a person looks at the evidence and decides, on the record, to keep
watching for a stated reason and a new date. What is not allowed is the fourth
outcome, which is the date passing with nothing decided. A calendar review and
a promotion criterion serve different purposes: the date forces a decision to
be made, and the criterion says what evidence would justify it. I have let that happen.
A review date in one of my own rules lapsed unratified, and the rule kept
describing the layer as if the question were settled. The fix was not a clever
mechanism. It was writing down that the date had passed, who owed the decision,
and what the current posture really was. How a shadow layer earns trust, and
loses it, is the subject of [Continuous Trust](13-continuous-trust.md).

---

## Labels as a backlog, and the audit parallel

Once every rule carries a label, the set of honour-system rules becomes
something I did not have before: an honest to-do list. It is not a wish list.
It is the list of rules that matter enough to write down and that I have not yet
been able to make the machine enforce.

I read it as a backlog with a natural ordering. Some honour-system rules are
cheap to mechanise, because the check is a pattern the existing gateway can
already see. Some are expensive, because the thing to be checked lives in a
person's judgement. Some should stay honour system, because the cost of a
mechanism would exceed the harm, and saying so plainly is a fine outcome. The
labels let me have that argument with evidence instead of vibes.

The first item I would move from honour system to mechanised is a person's
approval of a rule change, bound to the exact revision that merges. Today
nothing binds the approval to what merges, and that gap sits under every other
rule, because a rule that can be rewritten unnoticed is only as good as its
last edit. I sketch the design in
[The Knowledge Service](17-the-knowledge-service.md); it is a design only.

It also keeps me from a quiet form of cheating. If I want a rule to look
stronger, the only honest way is to build the mechanism and change the label
together, with the mechanism named in the same record. This is the same
instinct as [Documentation That Cannot Lie](01-documentation-that-cannot-lie.md):
the claim and the thing it claims about should be able to disagree out loud.

None of this is new to anyone who has sat through an audit. Auditors separate a
control that **exists** on paper from a control that **operates**, with
evidence it ran and caught what it was meant to catch. Those are different
findings, and the second is usually the more serious.

My three labels are a small-scale version of the same separation. A mechanised
rule that names its mechanism is a claim about design. What turns it into a claim
about operation is evidence: the mechanism emitted a verdict recently, on a
real request, and I can show it. A rule with a name and no recent verdict is a
control that exists on paper. The audit habit I borrowed is to ask for the
evidence of operation, not the description of the control, and to treat a
confident description with no evidence as a finding, not a comfort. It is the
same lesson as the one about a pipeline that went green: a job exiting zero
proves that it ran, not that it did what the sentence says. That one belongs to
the wider set in [Field Lessons](20-field-lessons.md).

---

## How labels drift, and what catches it

Labels are true on the day they are written and decay from there. A mechanism is
rewritten and its scope changes. A route is added that the guard does not know
about. A hook is removed in a cleanup and nobody updates the rule that cited it.
A shadow layer is promoted and the rules that leaned on it still say "honour
system", which is the harmless direction of drift, or a layer is demoted and
rules still say "mechanised", which is the harmful one.

The only defence I have found is periodic re-verification with a date on it.
Each check is small: pick a rule, read the mechanism it names, confirm it still
covers what the label says, and write down the date and what I looked at. The
finding goes into the record as evidence, not as assertion. "Verified on this
date by reading this file" is worth more than any amount of "this is enforced",
because it can be wrong in a visible way and be corrected.

When I write a correction, I keep the date and say what the old claim was. Rules
that quietly change history teach readers to distrust the history. Rules that
say "an earlier version claimed this, and it was false" teach them that the
record is willing to be wrong in public, which is the property that makes a
record worth consulting.

---

## What I'm learning in the lab

- **Some of my own labels were wrong for months before I checked.** I wrote them
  in good faith and nobody caught them, including me. That is the strongest
  evidence I have that labels need a verifier, and that author confidence is not
  one.
- **I do not yet know how to keep labels true across hundreds of rules.**
  Re-verification is manual today. I read, I compare, I write a date. It scales
  with my attention, and my attention does not scale. I can imagine a check that
  confirms a named mechanism still exists, but not one that confirms its scope
  still matches the sentence. That second part is judgement.
- **A label can be true and still mislead.** "Honour system" is true of a rule
  that is also, in practice, followed carefully because three people watch it.
  The label describes enforcement, not compliance. I keep them separate on
  purpose, and I am not certain the distinction survives a hurried reader.
- **I cannot yet prove an agent behaves differently because of the labels.** My
  claim that a false "enforced" makes an agent stop checking comes from
  watching sessions and from reasoning about how they read. It is an observation,
  not a measurement.

---

## Where this goes

I think any organisation that hands rules to agents will meet this, because the
agent is the first reader that takes the text at face value, every time, with
no folk knowledge to soften it. The rules that were fine for people, because
people knew which ones were real, become a quiet liability when the reader
cannot tell.

What I want is a system where the label is as checkable as the rule: a named
mechanism with a stated scope, a named reviewer, or an explicit statement that
nothing enforces it and what would. Where the honour-system list is short, and
shrinks because I built things, never because I relabelled them. And where a
reader, human or agent, can trust the label as much as the rule, because the
record has shown it will say "this one is only on the honour system" when that
is the truth.

This sits on the same foundation as the rest of the lab. The rules are
governance as code, as laid out in the [manifesto](00-agentic-delivery-manifesto.md),
and the knowledge service in [The Knowledge Service](17-the-knowledge-service.md)
is how a session finds them at the start of the day. The labels are what make
what it finds worth believing. The next concrete step in my lab is to
re-verify, rule by rule, every label that says mechanised, and to write the
date and the file I read next to each.
