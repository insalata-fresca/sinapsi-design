# Notes from a Lab: How I Think About Agentic Software Delivery

This is a collection of design essays about building and operating software
with AI agents, written in the first person. These are notes from a personal
lab run by one person. What runs, what only observes and what is only designed
is said in each essay. One mission record is published, without cost, and a
six-run prompt-injection pilot tests the model and not the gateway. There is no
comparison against a baseline and no adversarial test of the gateway itself:
see [the evidence page](https://sinapsi.insalata-fresca.ch/evidence.html).

## Where to start

The essays are the **last stop**. Start at the diagram-led site,
**[sinapsi.insalata-fresca.ch](https://sinapsi.insalata-fresca.ch)**. Each
deep dive there ends at the essay that argues it, and the essays hold the
reasoning. If you want the whole argument in one read first, there is a short
summary: **[Overview](OVERVIEW.md)** (also as [OVERVIEW.html](OVERVIEW.html)).

Each essay is the *thinking*, not the tooling: a principle, the design
rationale behind it, the tradeoffs, and what I am still learning. Examples are
invented or generalised from my own lab, and none identifies a real system.

The public code repository,
**[sinapsi-mcp](https://github.com/insalata-fresca/sinapsi-mcp)**, is a curated
snapshot of some of the tool servers. It can show typed tool contracts and input
validation for a few adapters. It cannot show that anything is deployed, or that
a control binds.

**If you read only three:**
[The Trust Plane](03-the-trust-plane.md) (the corridor, and what is and is not
enforced), [Field Lessons](20-field-lessons.md) (what running it taught me), and
[Honest Labels](18-honest-labels.md).

I change my mind when the lab tells me I am wrong, so treat these as
provisional and opinionated rather than settled.

## The essays

### Block 1: the Factory (agents that do the work)

- 00. [How I Think About Agentic Software Delivery](00-agentic-delivery-manifesto.md):
  the keystone. Two axes, the stages of autonomy, three rules, and control as
  reversibility plus review plus scope.
- 09. [Missions, Not Chats](09-missions-not-chats.md): structure agent work as
  bounded missions with a context bundle, verified on return.
- 07. [The Council](07-the-council.md): several independent models for the
  calls that warrant the cost.
- 05. [Journey-First](05-journey-first-design.md): model the user and the
  journey before any screen.
- 06. [Deterministic UI](06-deterministic-ui.md): every surface traces to an
  authored spec and is reconciled against it.
- 04. [Proving You Didn't Break It](04-proving-equivalence.md): equivalence by
  parallel run, not by "looks the same".

### Block 2: the platform of services

- 08. [One Stack, Reproduced](08-the-self-coded-stack.md): one canonical stack
  and image-first delivery as the precondition for letting an agent ship.
- 11. [Identity and Secrets Without a Human in the Loop](11-identity-and-secrets.md):
  scoped identity, runtime secrets, authorization by relationship.

### Block 3: applications

- 15. [Thin Applications](15-thin-applications.md): built on the platform,
  never around it.
- 19. [The Control Room](19-the-control-room.md): one cockpit, one door, one
  source.

### Block 4: governance as code

- 01. [Documentation That Cannot Lie](01-documentation-that-cannot-lie.md):
  derive documents from what the system did, and flag claims no evidence backs.
- 18. [Honest Labels](18-honest-labels.md): a rule is only as honest as its
  stated enforcement.

### Inside the platform

- 03. [The Trust Plane](03-the-trust-plane.md): mediated, reversible,
  accountable agent access (now called the agent corridor).
- 10. [The Tool Plane](10-the-tool-plane.md): an agent's capabilities treated
  as infrastructure.
- 12. [The Decision Trail](12-the-decision-trail.md): observability for
  systems that act without you.
- 13. [Continuous Trust](13-continuous-trust.md): governing a judge you do not
  watch.
- 02. [Grounding the Agent](02-grounding-the-agent.md): context from a live
  source of truth, not from memory.
- 17. [The Knowledge Service](17-the-knowledge-service.md): one service, many
  domains.
- 16. [The Data Spine](16-the-data-spine.md): a design study, publish once,
  keep it current, serve it.

### Practice

- 14. [Four Blocks](14-four-blocks.md): a map for running agents like a
  platform.
- 20. [Field Lessons](20-field-lessons.md): what running it taught me.

---

*A note on what is here and not here: these essays are deliberately
de-positioned. They contain no employer or client material and no operational
specifics of any real system (no addresses, inventory, topology, or
credentials), and are framed throughout as personal engineering thinking rather
than a product. Examples are invented or generalised from my own lab, and none
identifies a real system.*

---

Essays licensed under [CC BY 4.0](LICENSE).
