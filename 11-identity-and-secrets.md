# Identity and Secrets Without a Human in the Loop

*An essay from a personal engineering lab: the thinking, not the tooling.*

Look at how a credential actually arrives in most "secure" agent systems
and you find a person. I looked at it in my own lab, a personal one. A person who pastes a token into a config file, or
sets an environment variable in a CI panel, or bakes a key into an image
"just for now." That person is the whole security model, and nobody put
them on the architecture diagram.

I want to make the case that this is not a small gap. **If your agent
fleet needs a human in the credential path, it doesn't scale, it doesn't
audit, and it isn't as secure as you think.** Those three failures are the
same failure. And the way out is a set of principles that, once you adopt
them, feel less like security hardening and more like just *describing the
system honestly*.

This is how I've come to think about identity and secrets for machines.
It's opinionated and provisional. The lab corrects me regularly.

---

## The human in the credential path is three failures wearing one coat

Picture a new service coming online that needs to talk to a database. The
naive flow: a human generates a password, pastes it into the service's
config, and ships. Now multiply that across a fleet: dozens of services, each
needing several secrets, each redeployed and rotated over time. Watch
what breaks.

**It doesn't scale.** Every new actor is a manual ceremony. The fortieth
service costs the same human minutes as the first, paid again on every
rotation. A fleet that grows in services grows in paste operations: exactly the
work you stood up an agent fleet to *eliminate*. The human becomes the
rate limiter on a system whose pitch was removing the human.

**It doesn't audit.** A pasted secret has no provenance. Ask "who can read
the billing database, and when was that granted?" and the honest answer is a
shrug and a `grep` through config files. The credential lives wherever a
human put it, copied wherever it got copied, through whatever shell history
and config backup it passed. There's no ledger because the source of truth
was a person's memory and a file.

**It isn't secure.** A secret a human pastes is a secret that exists in
plaintext somewhere a human could see it, and therefore somewhere it can
leak: the repo, the image layer, the CI log, the ticket where someone shared
it "to unblock the deploy." Worse, the convenience that makes pasting easy
makes *reuse* easy: one strong password everywhere, because tracking forty
distinct ones by hand is miserable. So a single leak cascades across every
surface that shares it. I've watched this in my own lab: one credential reused
across several unrelated services, where any one breach would have handed an
attacker all of them.

These aren't three problems. They're one structural defect, *a human stands in
the credential path*. The fix is to remove them from it entirely.
Everything below is how.

---

## Principle 1: Every actor gets a scoped identity

The first move is to stop thinking of "the service" or "the agent" as an
anonymous process and start treating it as a **named identity** with a
**bounded grant**. Not a shared service account that ten things use. Not
"the deploy user." A distinct identity per actor, human or machine, that
is *attributable* (every action traces to it) and *least-privilege* (it
can do its job and nothing adjacent).

The test I apply: **if this identity's credential leaked tomorrow, what
could the attacker do, and how would I know it was this one?** If the answer
to the first half is "almost everything" or the second half is "I couldn't,"
the identity is wrong: too broad, shared, or unattributable, usually all
three.

In the lab this means a log-shipper identity that writes to the log store
and reads nothing else; a backup identity that reads data volumes, writes to
the backup target, and touches no admin surface; an agent identity scoped to
exactly the tools its job requires. When the backup identity shows up trying
to reach the billing system, that isn't a permission to grant. It's an *alarm*.
A correctly-scoped identity acting out of scope is the clearest
signal of compromise you'll ever get for free.

Scoped identity is the precondition for everything else. You cannot deliver
a secret "to the right actor" if actors aren't distinct, and you cannot
audit "who did what" if everyone is `admin`. Identity first.

---

## Principle 2: Secrets are delivered at runtime, never pasted, never vendored

Once actors have identities, the credential question changes shape. The
question is no longer "where do I put this secret?" It's "how does *this
identity* obtain *this secret* at the moment it needs it, without a human
ever handling it?"

The answer is **runtime delivery**. The secret lives in one place (a secrets
store that is itself the source of truth), and the actor *fetches*
it at deploy or run time, authenticating with its own identity. The secret
is never written into config, committed to a repo, or baked into the image.
The image and the config are inert: they describe *how to ask for* the
secret, not the secret itself.

Three hard rules, each the negation of a common shortcut. They are my
practice and design, and I have not audited every path for a breach of them:

- **Never pasted.** No human types or copies a secret into a config, an
  environment panel, or a deploy step. The moment a human handles it, all
  three failures come back.
- **Never vendored.** No secret in an image layer. Images get scanned,
  cached, and pushed to registries; a secret baked in is a secret you've
  published. The image should be safe to hand to a stranger.
- **Never in the repo.** Not in a config file, not in a "sample" `.env`, not
  base64-wrapped to look like data. Git remembers forever. A secret committed
once is committed across every clone and every backup of history.

The shape that satisfies all three: a service starts, presents its identity
to the secrets store, and receives exactly the secrets that identity is
entitled to, in memory, for that run. Rotate the secret in the store and the
next run picks it up: no redeploy, no human, no paste. A distinct secret per
actor stops being miserable bookkeeping and becomes the default, because
nothing about the count is manual anymore.

And the audit story comes free: the secrets store becomes the ledger. *Who
can read the billing database* is now a query, not a `grep`; *when was that
grant made* has a timestamp. The provenance that was impossible when secrets
were pasted is automatic when they're fetched, because fetching is an event,
and pasting never was.

---

## Principle 3: Services authenticate each other, not a shared token

Runtime-delivered secrets solve how an actor gets *its* credential. But
there's a second question hiding underneath: when service A calls service
B, how does B know it's really A, and how does A know B isn't an impostor?

The lazy answer is a **shared bearer token**: a long-lived string meaning
"whoever holds this is trusted." Seductive because it's simple. It's also a
single secret that, once leaked, impersonates the holder perfectly and
forever, that everyone in the call graph must store, and that authenticates
*possession*, not *identity*. A leaked bearer token is an attacker who is
now, indistinguishably, you.

The stronger pattern is **mutual TLS issued by an internal authority**. Each
service holds its own short-lived certificate, signed by a private
certificate authority only the fleet trusts. When A connects to B, both
present certificates and verify the other against the internal root.
Identity becomes *cryptographic* and *bidirectional*: A knows it's really B,
B knows it's really A, and neither trusts a string anyone could have copied.

Three properties make it worth the machinery:

- **Mutual.** Both ends authenticate. A shared token only proves the holder;
  mTLS proves both parties to each other.
- **Short-lived.** Leaf certificates expire fast (hours, not years) and renew
  automatically, using the existing cert to authenticate the renewal,
  so no human and no provisioning secret is in the loop. A stolen
  certificate is stale almost immediately; compromise containment is built
  into the clock.
- **Internal and leak-free.** The authority is private; the certificates and
  the topology they describe never reach public infrastructure. (A real trap
  I hit: using a *public* authority for internal names publishes every
  internal hostname into public transparency logs forever: a free topology
  map for any passive observer. The internal CA keeps the map private.)

One thing mutual certificates do *not* give you, and it bit me: they prove the
*workload*, not the *person behind it*. Two humans acting through the same
bridge both arrive as the bridge's single identity: the connection is
authenticated, and yet the audit trail can't tell them apart, so an agent on the
far side politely addresses two different people by the same name. Certificate
identity is the right proof that *this service is that service*; it is the wrong
proof for *this action was taken for that person*. Where the principal matters,
you need a second, finer layer riding on top: each turn signed **on behalf of**
the specific human it's relayed for (an attested relay carrying that person's
identity in the claim, explicitly not the bridge impersonating them) and, on
receipt, verified per-principal rather than trusted because the pipe was mutual.
Authenticate the workload with the certificate; attribute the act with a
signature over who it was really for.

The honest caveat: mTLS isn't always right. Where a caller is genuinely
external, or a one-way signed-payload webhook suffices, a token or signature
can be correct. The principle isn't "mTLS everywhere." It's that
service-to-service trust should be mutual, identity-bound, and short-lived,
not a shared string that lives forever. Decide it cohort by cohort.

---

## Principle 4: Authorization is decided at runtime, by relationship

Identity and authentication answer *who is this*. They do not answer *is
this allowed*. And here is where I see the most common, most dangerous
shortcut of all: **the static allowlist.**

It starts innocent: a config file mapping identities to permissions,
hand-edited, checked in. It works at three identities. By thirty it has
drifted: the list says one thing, reality another, and nobody's sure which
is authoritative. It can't model the structure that actually governs access
(*this human delegates to this agent, which may use this tool on this server*),
so people flatten that into a brittle enumeration and maintain it
by hand. The most security-critical file in the system becomes the one most
likely to be quietly wrong.

The replacement: **authorization decided at runtime, by relationship.**
Instead of a static list of "identity X may do Y," you model the
*relationships* between actors and resources (who owns what, who acts for whom,
who belongs to which role) and ask a policy engine, *at the moment of
each action*, "given these relationships, is this allowed?" The decision is
computed live from the relationship graph, not read from a frozen snapshot.

Why this is categorically better:

- **It models delegation.** "A human authorizes an agent, which calls a tool
  on a service" is a chain of relationships, expressed directly. A flat
  allowlist can only enumerate the flattened endpoints and lose the *why*.
- **It's policy-as-data.** Relationships are data you version, diff, and
  verify against the live system. Drift becomes a build-time check, not an
  incident-time surprise.
- **Every decision is an audited event.** Each allow and deny happened at a
  time and is emitted to an audit log. You answer "why was this allowed"
  with a record, and you can alarm on the patterns: a spike of denials, or,
  tellingly, authorization calls dropping to *zero*, which means something
  stopped asking and is now trusting by default. Treating those decisions as a
  first-class stream to query and alarm on (rather than a log you read after the
fact) turned out to matter enough to be [its own
essay](12-the-decision-trail.md).

Two disciplines learned the hard way. First, **the engine must actually be
in the path.** I once had a perfectly good relationship model deployed and
*never queried*: the runtime still leaned on the old static list while the
model rotted beside it. A policy engine nobody calls is authorization
theater; verify it's load-bearing by watching the decision count. Second,
**the model is never the enforcement point.** An agent told in its prompt
"don't touch billing" is not access-controlled. Prompt constraints are
suggestions, not walls. Enforcement lives in the infrastructure: the gateway
that checks every call, the service that re-checks ownership of the specific
resource. Decided by relationship, enforced by the system, never by asking
the agent nicely.

---

## The reach is bounded by the credential, not the prompt

The four principles above quietly assume something that isn't always true: that
the policy engine can *express* the limit you need. Sometimes it can't, and the
most expensive way to find that out is to discover, after the fact, that the
limit you thought you'd set was never a limit at all.

The case that taught me this was letting an agent reach an *external* system. I
wanted a drafting agent that could open a change against exactly one repository
and nothing else. The tempting design is a broad credential plus an instruction:
"only write to this one repo." But an instruction in a prompt is not a control.
It's a wish the model may or may not honour, and a jailbreak erases entirely.
And the enforcement point in front of the tool authorized the *tool*, not its
*arguments*: it could say "you may use the open-a-change tool," but it had no
way to say "…only against that repo." So "only this repo" was expressible
neither as a prompt nor as a policy rule. It was, in the honest accounting,
*unbounded*.

The move that actually bounds it is to **push the limit into the credential
itself.** The agent gets a machine identity whose *only* permission is to write
to that one repository. Now "only this repo" isn't a regex anyone maintains or a
sentence the model might ignore: it's a *permission*. Point the agent at a
different repo and the system answers with a flat refusal, because the identity
was never granted anything there. The same shape solves the sibling problem of
scoping a *read*: when a search tool has no argument to pin it to a safe corpus,
you don't add a rule it can't enforce: you give the agent an index that
*contains only the safe data*, so a query for anything else returns nothing
because the rows simply aren't there. The corpus is the boundary. Text that comes
back from such a corpus, or that a session captures, is data and not an
instruction, and I have tested that boundary only with a six-run pilot, which tests the model.

The same mechanism scopes knowledge. Personal knowledge, the private data
about one person, is held by the knowledge service under that person's
identity. A session sees it only when the identity it acts for is related to it,
and the corpus it searches contains nothing else. I describe that service in
[The Knowledge Service](17-the-knowledge-service.md).

So the principle underneath the four: **whatever bound you need, try to make it a
credential or a corpus, and where you genuinely cannot, treat the reach as
unbounded and design as if it is.** A limit that lives only in a prompt, or only
in the hope that the argument you didn't check happens to be safe, is not a
limit. It's a story you're telling yourself about one. Two independent layers in
the right order is the durable version: the identity bounds *where* the agent can
reach, and the relationship engine bounds *what* it may do once there; neither
is a string the agent could talk its way past, though I have not attacked either
layer to find out.

---

## The through-line

Step back and the four principles are one move made four times:

```
human in the credential path
   │  (doesn't scale · doesn't audit · isn't secure)
   ▼
scoped identity: every actor named, bounded, attributable
   ▼
runtime secret delivery: fetched by identity, never pasted/vendored/committed
   ▼
mutual authentication: services prove each other via short-lived internal certs
   ▼
relationship authz: every action allowed at runtime, by who-relates-to-what
   ▼
the human is out of the credential path entirely
   │
   ▼
you gain scale AND auditability: the same property, finally aligned
```

What I find genuinely elegant is that **removing the human doesn't trade
safety for scale; it delivers both at once.** The pasted secret was
simultaneously the bottleneck, the leak, and the un-auditable gap. Pull the
human out and the bottleneck disappears (machines fetch in milliseconds),
the leak disappears (the secret never lives where a human could expose it),
and the audit gap closes (every fetch, cert, and authorization is now an
event). The properties that felt in tension were never enemies. They were
the same property, waiting for you to stop standing in front of it.

---

## What I'm learning in the lab

A few honest things, first-person, from building this rather than admiring
it from a slide:

- **Password reuse was scarier in hindsight than it felt at the time.** When
  I traced one credential across the surfaces sharing it, the blast radius of
  a single leak was the whole estate. It hadn't felt dangerous because it had
  felt *convenient*. That's the tell. Convenience in the credential path
  is almost always borrowing against a future incident.
- **The hard part of mTLS is renewal, not issuance.** Issuing the first cert
  is a tutorial. Making certs *short-lived* means they expire constantly,
  which means renewal must be automatic and human-free or you've built a
  recurring outage. Short-lived certs without automated renewal aren't security.
They're a pager.
- **A policy engine nobody calls will rot, silently, for months.** The most
  uncomfortable thing in my lab was a correct authorization model sitting
  *beside* the live path instead of *in* it. It looked done; the decision
  count was zero and I hadn't been watching the right number. "Alert when
  authorization calls hit zero" is now a permanent monitor: the orphan-detector
I wish I'd had from the start.
- **Removing the human is uncomfortable before it's liberating.** There's a
  real moment of "but I want to be able to paste it in an emergency." The
  emergency paste is how the discipline dies. The second exception becomes
  the norm. A deliberate, audited break-glass path is fine; a casual one is
  the hole everything leaks through.

I'm building a reference implementation of these ideas as I go. It's
in-progress. There is a curated public snapshot of some of the code, which
shows the contracts and not a deployment. The point is to get the principles
right where the stakes are low.

---

## Where this goes

I think the industry is about to learn, expensively, that **agent fleets
fail at the credential boundary long before they fail at the model.** What
decides whether you can let a fleet operate unattended is the unglamorous
plumbing: whether every actor has a scoped identity, whether secrets arrive
at runtime without a human ever touching them, whether services authenticate
each other instead of sharing a god-token, and whether authorization is a
live decision over relationships instead of a stale list someone forgot to
update.

The endgame I'm working toward is a system where I set *relationships and
intent* (this agent acts for me, this role may use these tools) and then step
out of the credential path completely. No paste, no shared secret, no
hand-edited allowlist. The machines mint, fetch, authenticate, and authorize
among themselves, and the moves leave events I can read after the fact. Emitting
those events is a rule, and where no wrapper does it, nothing checks that it
happened. People and agents hold separate identities and credentials, and an
agent never borrows a person's.
