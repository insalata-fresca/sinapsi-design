# The Personal Data Vault

*An essay from a personal engineering lab: the thinking, not the tooling.*

I had a fairly long list of things I wanted from a file service. The
question that settled it for me was how I would get one document back on
a day when I could get at the backup and the file service was broken.

I wanted to type `cp`.

That sounds like a preference for a familiar tool. I would quite happily
use another one. What I wanted was to be able to recognise the document
by its name, copy it somewhere safe and open it, before I had worked out
what was wrong with the service. It took me a while to see how much of
the design followed from that one small recovery.

---

## The two readers

One reader is me, on a phone or a computer. I want to file something
where I will look for it, take a picture, change a document on the train
and have the change turn up when I get home. I care quite a lot about
what happens if I also left a copy open on the computer.

The other reader is a piece of software I wrote. I want it to be able to
walk the collection, extract text, ask a model about a difficult page and
tell me what it could not read. I expect to replace most of that software
several times in the life of a photograph.

For photographs I want the application to take new uploads separately
and read the existing collection of originals in place, with no write
access. I can afford to lose a thumbnail. I want to be able to rebuild
the library without risking an original.

I also want sharing to work in both directions. When I checked in
August 2026, the application could see only phone uploads. It had no
access to the existing collection, and sharing worked in one direction.
I have yet to verify full coverage or two-way sharing.

For documents I tried two ways of keeping the files. Both gave the first
reader a perfectly ordinary folder. I had to look underneath to find the
difference.

## What I gave up for a directory

One service kept commits, trees and blocks addressed by their content.
It knew how to assemble my document. Looking at the backup I could see
the blocks. To go from the name I knew to the bytes I wanted, I would
have to recover enough of the service to interpret the store, or have
another complete copy to hand.

There is a good reason to take that bargain. Identical blocks can be
stored once. When I measured the cleaned document set I found 150
redundant copies in 93 groups, 133 MB or **8.4%** of the set. I had
already taken temporary duplicates and a phone backup out of the count.
That is a measure of duplicate files in one collection. I did not measure
how many blocks the two installations would actually save on disk.

I chose the POSIX driver of the other service. A document has a path and
the ordinary file at that path contains the document. A tool that knows
how to read a PDF can start there. I can try a new extractor against a
read-only copy without teaching it the storage service's idea of a file.

I still want a consistent snapshot with the extended attributes intact
for a full recovery. Copying out one file gets me its contents. It does
nothing to reconstruct the history of my edits or who I shared it with.

---

## The copy that never reached the backup

There was one thing I was unwilling to take on trust before choosing.
I took two clients offline, changed the same file on both, then let one
sync and the other follow.

Both edits survived. On the second client I found the first edit under
the original name and my second edit beside it as a conflicted copy.
That looked like a pass. Then I went looking for the second edit on the
server.

It wasn't there.

The client had carefully saved my work on the one machine on which I
had done it. The other service would have put the conflict on the server
where I could see it from any device. With the one I chose, I could take
a perfect backup of the server and still lose that edit by wiping the
laptop.

I accepted that disadvantage. It changes what I mean by checking that a
machine has finished syncing before I retire it. I have to look for the
copies it deliberately kept to itself.

## The write I would have got wrong

Once the files were ordinary files I had an attractive nuisance on my
hands. If I can read a page directly, why shouldn't a program that has
straightened it write it back the same way?

I tried overwriting a file through WebDAV and fetched the previous
version. I got the old bytes back. An overwrite on the filesystem went
round the part of the service that saves a version. The new file was
there, looking just as healthy in both cases.

So I separate reading from changing the collection. The watcher has a
read-only view. An event tells the reader to look again. The read-only
WebDAV mount I want bulk readers to see has no operation for writing a
file. The assistant's own file tools are a different surface: they can
create or organise files when asked, with a rule never to overwrite an
existing file unless explicitly told. I would be making a much larger
claim if I called either the ingestion service or the assistant's file
access read-only.

There is a useful exception. For an old format I sometimes make a copy
in a format the reader understands. That step can create a sibling over
WebDAV, with a condition that fails if the destination already exists.
The original stays where it was. A deliberate change to existing content
goes through the versioning interface, and a deletion goes through the
trash. What matters to me is which of those operations a particular
reader can actually reach.

---

## What I'm learning in the lab

Two documents with the same hash can still be worth keeping in two
places. Imagine the same receipt filed under both a project folder and
a yearly archive. I am happy to extract the text once. If a tidy-up
tool removes the second copy it has made a judgement about the archive
on the strength of a fact about bytes.

That is where I draw the line between the vault and
[the private memory plane](21-the-private-memory-plane.md). The vault
keeps both files, their names and their history. The catalog can say
that I have seen this content before. A note about why the receipt mattered
belongs with its evidence in memory. I can revise the note without
reorganising the archive, and I can throw away an index and start again
from the files.

I chose the arrangement that makes that last experiment cheap. I paid
for it in duplicate storage and in having to remember where to look for
an offline edit. If I ever change file services again, I know the first
two things I will try. I will recover one document with the service down.
Then I will go and look for the other edit from a third machine.
