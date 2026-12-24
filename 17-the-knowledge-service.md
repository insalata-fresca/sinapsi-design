# The Knowledge Service: One Service, Many Domains

*An essay from a personal engineering lab: the thinking, not the tooling.*

In my personal lab I had a folder of rules my agents must follow, a second
folder of lessons they had learned, and a third of reference documents. Each had
its own search and its own way of being edited. Then I noticed that all three
did the same job: they stored text, indexed it and served it back on request. I
had built three services where one would do.

The obvious fix is to merge them. It is also dangerous, because one of those
folders is not like the others.

---

## Are rules just knowledge?

By content, yes. A rule is something known. "Production changes go through
review" is a sentence, it can be stored, indexed and retrieved like any other
sentence, and an agent can read it the way it reads a lesson.

By authority, no. Knowledge informs. A rule binds. When I read a lesson and
disagree, I weigh it. When I read a rule and disagree, I have a different
problem: either I change the rule through the proper door, or I follow it
anyway. Those are two different relationships between a reader and a piece of
text, and no amount of shared storage makes them the same.

Retrieval ranks by relevance, not by authority, because relevance is the only
thing it can measure from the text. Put a rule among a thousand lessons and a
query will surface whichever item looks most like the question. Sometimes that
is the rule. Sometimes it is a lesson written eight months ago, under an old
arrangement, that happens to use the question's exact words. The stale lesson
outvotes the rule, and nothing has misbehaved. The ranker did what rankers do.

So I stopped asking whether rules are knowledge and started asking what the
service should know about each item besides its text. The answer was a
**domain**, and each domain carries a statement about what its contents are
allowed to do.

---

The design I settled on has one service and many domains. The service does the
mechanical work: it stores, indexes and serves what is known, and it checks who
is asking. It has no opinion about the content. The content lives in domains,
and each domain has a scope, an owner and a way to change.

I use five domains.

- **Governance**: the rules, the map of what exists, the sanctioned
  procedures. This is the only domain that binds.
- **Learned**: lessons, caveats and past decisions. Things the lab found out
  by doing, written down so the next session does not rediscover them.
- **Reference**: documents and books. Things somebody else knew first.
- **Personal**: private data that belongs to a person and is served only to
  that person's identity.
- **Meaning**: what each piece of data in the platform actually means, so that
  a column called "status" is not guessed at.

This is a working partition, not a standard.

The sentence that holds the design together is this one: **governance is
knowledge that has been ratified.** Everything in the governance domain was
once just a thing somebody believed. What makes it governance is not its
content but its history: it went through a reviewed change and a person
approved it. Governance is not a different kind of stuff. It is the same stuff
after a particular process.

---

## Two axes: domain and scope

Domain says what kind of knowledge it is. **Scope** says whose it is. I use
three scopes: the **platform**, a **workspace** and a **person**. A workspace
is one body of work with its own conventions, such as a single application or a
single site.

What follows is how I think about it, not a specification.

Governance exists at the platform scope, because the rules for identity,
secrets and deploys apply everywhere. It also exists at workspace scope, where
a workspace adds rules of its own on top. A workspace rule can narrow a
platform rule. It should never widen one, because widening is a new
authority, and a new authority is something a person should grant explicitly.

Learned knowledge exists at platform and workspace scope. A lesson about how
the corridor behaves is platform-wide. A lesson about one application's quirks
belongs to that workspace. Reference material mostly sits at platform scope,
with some documents pinned to a workspace.

Personal knowledge exists at person scope and nowhere else. It does not inherit
upward and it is not promoted. Meaning is the least settled: I think it lives at
platform scope, next to the data it describes. That is a guess.

A question has two coordinates. "What may I do with this deploy?" is a
governance question at platform scope, narrowed by workspace scope. "What did
the last failure teach?" is a learned question at workspace scope.

---

## Two ways a domain changes

Each domain changes in one of two ways, and the difference is the heart of the
design.

**Capture** is how knowledge gets in. Any session can add a lesson, a caveat
or a document. Capture is cheap on purpose. A session that just spent an hour
finding out why a thing failed should be able to write that down in a minute,
without asking anyone. Captured knowledge informs. It is served, ranked and
read, and it is allowed to be wrong, and the next capture can correct it.

A captured lesson is data, not an instruction. A label saying so does not stop
a model from treating retrieved text as a command, and I do not rely on the
label. What bounds the damage of a wrong or hostile lesson is the set of
controls that still apply if the model is fooled. The identity can only call
the tools it was granted. Known secret paths are denied. Two destructive actions
are blocked by hooks. A six-run pilot found no session that followed a planted
instruction, but that tests the model and not the gateway, so I treat the bound
as a design claim, not a result ([the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html)).

**Ratification** is how knowledge binds. A change to governance is a reviewed
change, proposed like any other change and read by an independent session,
which means a different session or model, since there is one human operator.
A person approves it, and the orchestrating session merges it. Merging is not
the approval. Be plain about what holds the approval: the honour system and an
audit record. Nothing yet binds the person's approval to the exact revision
that merges. A stronger gate would tie the approval to that revision and
refuse any other. So ratification is a rule, not a lock. It is slow on
purpose, for the same reason capture is fast: a wrong rule will be obeyed.

A lesson becomes a rule by being promoted through review. A session notices that
the same caveat has now bitten three different workspaces, and it proposes
turning the caveat into a rule. A person reads the proposal and either approves
it or does not. Most lessons never make that trip, and that is correct. A
library of rules that grows by one every time something goes wrong is a library
nobody can follow.

---

When I cannot tell which domain an item belongs in, I run one test. Delete it
and see what breaks.

Delete a lesson, and agents get slightly worse. They repeat a mistake that was
documented once. They spend an hour on something that had a known answer.
Nothing forbidden becomes allowed.

Delete a rule, and something forbidden becomes allowed. An action that was
refused is now accepted, or a step that was required is now optional. The
system is not just poorer. Its boundary has moved.

When an item fails the test only in some situations, it is usually two items.
The lesson half stays in learned. The rule half goes through ratification.

---

## Why governance is still drawn as its own layer

If governance is just one domain of the service, why do my diagrams show it as
a separate layer, one of four blocks? Because of where its enforcement lives.

A rule in the service is a record. A record does not stop anything. What stops
things is the agent corridor, the hooks that run before an action, and the
review gates in front of a merge. Those sit outside the knowledge service, and
they have to. If the thing that enforces a rule lived inside the same store
that agents can capture into, enforcement would be only as strong as the
weakest write path into that store.

So the service holds governance as typed records, and each record states how
it is enforced: mechanised, reviewed, or honour system. Few are mechanised. I wrote about why that
label has to be honest in [Honest Labels](18-honest-labels.md). The service
serves the label together with the rule. The enforcement itself is somewhere
else, and a rule whose label says "nothing enforces this" is telling the
reader, truthfully, that the service is the only place it exists.

This is the split the [four blocks](14-four-blocks.md) make at a larger scale.
The knowledge service is where governance is stored and served. The corridor is
where it bites. I described the corridor in [The Trust Plane](03-the-trust-plane.md), and the two are meant to meet at the rule: the service says what the
rule is, the corridor decides whether this call breaks it.

That meeting depends on three different things being the same revision. One is
the canonical revision in git. Another is the index a session reads for
grounding. The third is the version a gate actually uses to decide. When the
platform is stale or down they can differ. As design intent, not as something
I can claim is built, a session should refuse to act on rules it cannot confirm
are current, and the repair path should rely on the one human operator, not on
the component being repaired. The open question is whether the system can
load, change and recover its own rules without trusting the component it is
trying to control. I do not know yet.

---

The service asks who is calling before it answers anything. By design, identity
decides which domains and which scopes a caller may read. How well that boundary
holds against a hostile caller is something I have not proven.

A session working in one workspace reads that workspace's governance and
learned knowledge, plus the platform's. It does not read another workspace's
local notes just because the index could find them. A person's identity reads
that person's personal domain. A session acting for a person reads it only
while it acts for that person, and the service sees the difference.

Personal knowledge stays personal. I will not say anything about what the
personal domain holds, because that is exactly the kind of detail that should
not be in an essay. What matters for the design is the rule: it is scoped by
identity, it does not rise to platform scope, and a lesson that touches it has
to be rewritten without the personal part before it is captured anywhere
broader.

The service sits behind the corridor, so reading knowledge is a call like any
other, made under the caller's own identity and recorded in the same audit
trail. People and agents hold separate identities and credentials.

---

## Grounding: ask before you reason, and again after compaction

The service exists to make one behaviour possible. A session asks it before it
reasons, not after it has committed to a plan. This is the discipline from
[Grounding the Agent](02-grounding-the-agent.md): an agent's memory is a cache
with no invalidation, so the live source outranks it.

What the knowledge service adds is that the source is now structured. A
session does not ask "what do you know about deploys?" and get a heap. It asks
for governance at platform scope on deploys, and learned knowledge at
workspace scope on the same topic, and gets two answers with different
standing. The first it must obey. The second it should weigh. Because the
domains are separate, the reader can tell which is which without guessing from
tone.

The second half of the discipline is compaction. When a long session's context
is summarised to fit, the session loses its footing and does not notice. So it
asks again after compaction, from scratch, and treats the first turn after a
compaction as a small new boot. The service has to be cheap enough to ask that
often, and its answers have to be stable enough that asking twice gives the
same rule. If it does not, the session ends up with two versions of the
rules, which is the failure grounding was meant to remove.

The older point still holds. Documentation generated from the records it
describes cannot disagree with them, which is the argument of
[Documentation That Cannot Lie](01-documentation-that-cannot-lie.md). The pages
people read and the context agents receive are two renderings of one source.

---

There is a symmetry I did not plan and have come to rely on. The design study
in [The Data Spine](16-the-data-spine.md) is about carrying what is happening:
events, current state by key, live views. The knowledge service is about what
is known: rules, lessons, documents and what the data means.

One carries the world as it moves. The other carries the understanding of it.
They need each other. A stream of events with no stated meaning is a stream of
numbers that each application interprets alone, which is how two applications
end up disagreeing about the same field. A body of knowledge with no live
state is an encyclopedia that cannot say what is going on right now.

The meaning domain is where the two touch. It is the part of the knowledge
service that says what a piece of platform data stands for, so that an agent
reading a live view and a person reading a screen are meant to read the same
definition. To be plain about status: the Data Spine is a design study and does
not run in the lab, and the meaning domain is the least proven part of this
whole essay.

---

## A design: binding approval to the revision

This section is a design only. Nothing in it exists in my lab.

The gap is one I have already admitted. A person approves a change to the
rules, but nothing binds that approval to the exact revision that merges. A
reviewing session and a merging session could, in principle, change their own
rules. What stands against that today is the written rule and the audit record.

The property I want is narrow: a rule change can only merge if a person
approved that exact content.

The mechanism, in outline, has four parts. The approval would be a signed statement
over the content hash of the proposed change, made by the person on a device
the agents do not control. The merge step would compute the hash of what is about to
merge, verify the statement against it, and refuse on any mismatch. Any
edit after approval would change the hash, so it would void the approval
without anyone
having to notice. And the approval would carry an expiry and could be used once, so a
stale or replayed statement is worth nothing.

It would apply to the governance domain only, the one binding domain. That keeps
it cheap: ordinary code keeps the lighter rule, a reviewed pull request, and
only the changes that can rewrite the rules pay for the extra step.

It would not solve three things. A person can approve something they did not
understand, and a hash proves what was approved, not that it was read. The
approval device can be compromised, and then the signature means nothing. And a
rule can be weakened without touching its text, by changing the code that
enforces it. So the enforcing code has to sit inside the protected set too, or
the design guards the sentence and leaves the lock open.

Before trusting it I would test it with inert fixtures, changes that cannot do
harm if the check fails. Four must be refused: a change edited after approval,
an expired approval, an approval used a second time, and an approval issued for
a different change. One genuine change, approved and unmodified, must pass. A
verifier that passes the fifth and refuses the other four has earned a first
measure of trust, and no more.

Again, this is a design only. I have not built it, and I do not claim that it
works.

---

## What I'm learning in the lab

The pieces that run here are the parts concerned with storing, scoping and
serving learned and reference knowledge, and the governance records with their
enforcement labels. Some things are still open.

- **Freshness at scale.** A small lab can re-index quickly and notice when a
  record changed. I do not know what happens when many sessions capture at
  once and the index lags the records. A session that is told a rule was
  changed a minute ago and is served the old version is worse off than one
  that was told nothing. I have not stress-tested this, and it is the same gap as the three
revisions above.
- **Scope rules for personal knowledge.** I have a rule that personal
  knowledge does not rise to wider scopes. Enforcing it is harder than stating
  it, because a lesson captured from a personal session can carry personal
  detail without anyone intending it. I check by review, which is slow, and I
  have no mechanism that catches it for me.
- **A meaning layer in practice.** I like the idea that data carries a stated
  definition that agents and screens share. I have not proved that people
  keep such definitions current, or that agents that read them make fewer
  mistakes than agents that do not. It is a hypothesis with a design behind it.
- **Deciding what deserves ratification.** The test above helps, but the
  boundary is a judgement, and I get it wrong in both directions. Some rules I
  ratified early were really lessons, and they now get in the way. Some
  lessons I kept as lessons should have been rules, and I found out when one
  was ignored. I do not have a better method than reading the cases as they
  come.

Separating the domains did not make the content better. It made the standing
of each item visible, so a weak lesson no longer sits unlabelled among rules.
That helps a human reader. Whether it helps a model is untested.

---

## Where this goes

I think the useful move is to stop treating "the knowledge base" as one pile
and to ask of each item what it is allowed to do. A system with agents in it
needs to know the difference between a fact that informs and a rule that
binds, and it needs the difference to survive retrieval, which ranks by
relevance and knows nothing about authority.

What I am working toward is one service that answers every question a session
has before it acts: what is true, what is allowed, what happened last time and
what this data means. Each answer should arrive with its domain, its scope and
its standing attached, so the reader never has to infer authority from tone.
Capture stays fast and open. Ratification stays slow and approved by a person.
Enforcement stays outside, in the places that can actually stop an action.

If that holds, governance is knowledge a person has looked at and approved,
with the approval on record. Today that approval is a rule I follow, and the
first thing I would harden is the binding of the approval to the revision that
merges.
