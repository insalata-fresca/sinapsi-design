# Go and C# After Delivery

*An essay from a personal engineering lab: the thinking, not the tooling.*

I made Go the default for new services in my lab. Then I went back to
the work I had delivered and asked whether I could see the difference.

I could. If I picked the time a successful check took, Go looked very
good. If I picked how long a task stayed on the books, C# looked very
good. If I kept that second measure and narrowed the question a little,
Go looked very good again.

I would have been quite capable of stopping after the first answer.
Here is what I found when I kept going.

---

## Why I changed the default

My small services ran on a mix of .NET 8 and .NET 9. Both versions
reached the end of support on the same day, so I had a lot of the same
maintenance to do at once. My notes from the decision describe a nightly
scan full of CVE findings in the base images. A finding in a common base
can turn up in image after image. Counting the lines would be a dreadful
way of estimating how many mistakes I had made writing C#.

I had also had a group of services run into the memory cap on the host
they shared. I had given them too little room. There was no corresponding
run of the same services in Go. I cannot tell you that changing language
would have kept them up.

Those experiences changed what I wanted to carry around with the next
small service. Where the dependencies allow it, I like being able to
build a static binary and put very little else in the image. I still
owe a rebuild when a library compiled into that binary needs fixing.
I can make a choice about the maintenance I am willing to take on
without having a measurement of the memory I will save.

That choice also spoiled the experiment before I started it. From then
on, being new was itself a reason for a service to be written in Go.

## The clock I can read quite well

I looked from 6 December 2026 to the point on 20 December when I took
the reading. The last day is partial. For the first question I took
successful continuous integration (CI) runs on pull requests, including the
time spent waiting.

| What I counted | Go, four repositories | C#, one solution |
| --- | ---: | ---: |
| Successful runs | 86 | 44 |
| Median elapsed seconds on those runs | 83.5 | 166.5 |
| Pull requests whose first observed check passed | 38 of 44 | 18 of 20 |
| Reviewed tasks with at least one request for changes | 20 of 28 | 12 of 17 |

I have put the denominators in because I changed the thing I was
counting twice in four lines.

If I push three times to the same pull request I can contribute three
successful runs to the first line and only one first check to the third.
One first check on the Go side was cancelled. I left that pull request
in the denominator. And a task can take several pull requests. For the
last line I counted a reviewed task once however many times somebody
asked for a change. Two completed C# tasks had no review on record.

I would quite like to have the shorter wait. But one repository supplied
50 of the 86 successful Go runs. Two of the Go workflows had medians of
147 and 170 seconds. The C# check built and tested a larger solution.
The queue, the cache and what I chose to run on every change all come
along for the ride. I timed the pipelines I had built.

A request to narrow the scope of a change counts just as much in that
last line as a reviewer catching a mistake. A bug that everyone missed
can sail through all four lines.

---

## The clock that changed its mind

For completed tasks I had a creation time and a last update. I subtracted
one from the other. The median was **5.61 hours for Go and 1.35 for C#**.
There were 28 Go tasks and 19 C# tasks. Eleven of the 28 were large. Two
of the 19 were.

So I took only medium tasks with the same recorded model and harness
assignment. In one such group I had nine on each side. The medians were
now **0.87 hours for Go and 3.58 for C#**. In another I had three on each
side and got 1.70 and 2.43 hours respectively.

I can reverse the order by changing the mix. I cannot tell how much of
that reversal size alone explains. Even in the group of nine, the effort
setting was missing on most of one side and specified on most of the
other. An assignment tells me what I asked to run. It is weak evidence
of what actually ran.

There is a more elementary problem with my subtraction. Suppose I finish
something on Friday and add the evidence on Monday. I have just charged
the weekend to the language. Waiting for review, waiting to deploy and
editing the record later all get into that number. Work still open at
the cutoff gets no time at all in this comparison.

## What I would measure next time

I am keeping the default. The maintenance question that led me to it
still matters to me. I have learned something useful about the wait for
a check and very little about which language gets a feature delivered
sooner. I cannot rank them for defects, human help or productivity. I
lack comparable memory readings under the same load, and I cannot split
the old usage totals into tokens or cost by language after the fact.

That last gap at least has a fairly small repair. On 20 December 2026
I merged and deployed additive, optional fields on the ledger's routing
runs so new runs can carry `repo`, `language`, `input_tokens`,
`output_tokens`, `cached_tokens` and `cost_usd`, with separate sample
counts for reported token and cost entries. An old run for which I have
no price stays unpriced. It would be very easy to make the older work
look wonderfully economical by writing a zero there.

The capability is now live, collection per run is optional, and no
longitudinal window has been measured with it yet. Next time I want to
start by checking how many runs actually reported those fields, pick
comparable work and say what I paid for it. I would still have to go
looking for the bugs.
