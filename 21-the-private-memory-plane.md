# The Private Memory Plane

*An essay from a personal engineering lab: the thinking, not the tooling.*

Suppose I ask an agent which friend offered to bring a sketchbook on
our next walk. We had all agreed to record and transcribe our planning
call and to use voice matching. The agent finds "I'll bring one" and
gives me a name. Now suppose it is wrong.

I can listen to the minute in question and correct the answer. What bothers
me is what happens if, in the meantime, the agent has added a line to my
notes about that person. The next time I ask, the line is there in writing.
If I also get the transcript back, it looks remarkably like corroboration.

I want a memory that can help me with the first question. I have spent more
time on how to keep it from doing the second thing.

---

## What I was prepared to share

I keep only my own solo recordings and recordings made with everyone's
prior consent. Before I record or transcribe a conversation, everyone
must agree to that use. Enrolling a voice and attributing speech each
require separate, explicit consent from the speaker. A meeting without
everyone's consent stays out of the system.

In [Essay 17, The Knowledge Service](17-the-knowledge-service.md), I
describe a logical personal domain scoped to one person's identity.
Here in Essay 21 the boundary is also physical. I host the memory
plane separately.

I keep a graph of relationships, with a history and sources. I want to be
able to follow a reference from there to a passage in a recording or an
entry in a document catalog. Even the question of whether I have a document
about somebody can be quite personal. I would have to protect the result
count, the search index and the names in the work queue as carefully as I
protected the document.

Imagine doing that by adding a filter to search. I would have to remember
the filter again when I wrote the tool that lists failed jobs. I know which
of those two tools I would spend longer reviewing.

So I gave this work a host of its own, a confined system with its own
Postgres and pgvector. The physical separation I mean is where the data
sits. The tables and vectors are kept off the shared database. The host is
a container. I make no claim to separate hardware or to protection from the
person who administers it.

I pay for another database to back up and recover. In return I can leave an
entire class of questions out of the shared agent's index. I even want the
shared indexer to refuse to start if someone adds the private collection to
its configuration. Forgetting to leave a thing out is an easy mistake to
make on the day you are fixing an incomplete index.

---

## The little copy I nearly get for free

A watcher needs to tell a worker there is a recording to process. In most
of the lab I would publish an event and be rather pleased that I could
replay it later. Here, one convenient field, the filename, could give away
who met whom. I would have made a second archive with its own readers and
its own ideas about how long to keep things.

I keep that event stream inside the boundary. An opaque health signal can
leave. A title, a filename and the history of a job stay inside. I use a
deny-by-default rule for outbound connections and list the destinations
the work requires. There are two quite different questions here. A packet
filter can stop a connection to an unlisted destination. It has no opinion
about what I put in a message to an allowed one.

That is why I care about the shape of the message even with the filter in
place.

## Two ways in

For ordinary questions I designed a narrow search through an authenticated
bridge. I have to allow the workspace, bind the project and give it a
credential scoped to that collection. Being able to discover a collection
confers nothing. Depositing material is a separate decision, denied by
default.

The other way in is a maintenance workspace on the host, off by default.
Its list of tools is short. The identities for looking at mail and files
have read-only scopes. Fixing a reference in my notes gives me no reason
to give that workspace the run of the rest of the lab.

For the audit I want two append-only records per access. One says who
asked for what. The other says what happened to the request. If I can
find the first and cannot find the second, I have an unanswered
question. I would hate to count that as a refusal. I want to be able to do that accounting without
copying the answer into the log.

---

## What the check can read

I gave a lint check in continuous integration the rather ambitious name
"no fabrication". It can reject a timeline entry with no source, follow a
reference and fail if it goes nowhere, and keep raw mail bodies and binary
files out of the notes. Those are useful, mechanical reasons for refusing
a change.

Go back to the sketchbook. If the recording exists and the reference points
to the right minute, the check can be entirely satisfied with a sentence
that attributes the promise to the wrong person.

So enrolment for voice matching is explicit. A match is a suggestion for
a human to listen to. The proposed addition to the graph goes through
review. If I cannot tell, I can keep the passage and leave the speaker
open. I lose an answer today. I get to ask the question again tomorrow
without first having to find and undo my own guess.

## What I can vouch for

I have a running, confined host. I can name the outbound filter and the
checks on proposed changes, and the particular mistakes each can stop. I
would need fresh tests of the allowed and denied paths to claim that the
whole boundary holds today.

Search in shadow lets me inspect what it would return. That observation
authorises no caller. I count opening the bridge as a separate step, gated
on the access records and a tested way to turn it off. I make no claim here
that the two records reconcile in live use, that a voice trial warrants
batch attribution, or that the catalog covers everything I own. Those are
three different things to prove.

---

## Where this goes

The division I keep coming back to is that the vault holds bytes and
memory holds meaning. If I move a document, I want to repair the reference
in the catalog. If I change my mind about who made a promise, I want to
amend a line in the graph and leave the source alone.

The first half of that bargain is in [The Personal Data Vault](22-personal-data-vault.md).
The second is why I care so much about [Honest Labels](18-honest-labels.md).
I have a machine that can check whether I supplied a source. I am still
the one who has to listen to it.
