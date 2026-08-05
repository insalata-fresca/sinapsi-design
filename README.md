# Notes from a Lab: How I Think About Agentic Software Delivery

This is a collection of design essays about building and operating software
with AI agents — written in the first person, from a **personal engineering
lab**. It is not a product, a company, or anyone's roadmap. It is the place I
go to answer hard questions with my hands instead of my opinions, and these
papers are what I've concluded so far.

Each essay is the *thinking*, not the tooling: a principle, the design
rationale behind it, the tradeoffs, and what I'm still learning. Examples are
deliberately neutral and invented. There is a reference implementation behind
much of this — the MCP servers and shared .NET libraries — at
**[sinapsi-mcp](https://github.com/insalata-fresca/sinapsi-mcp)**: where these
essays reason about agentic software in prose, that one reasons about it in code
you can compile and run.

I change my mind when the lab tells me I'm wrong, so treat these as
provisional and opinionated rather than settled.

## Start here

**[Overview — What It Takes to Let an Agent Ship, and Not Regret It](OVERVIEW.md)**
The integrative hub: the whole argument in one read, with a map into every
essay. Start there, then come back for depth.

## The essays

Start with the overview, then the manifesto; the rest can be read in any order.

0. **[The manifesto — How I think about agentic software delivery](00-agentic-delivery-manifesto.md)**
   The keystone. Two axes (autonomy ↔ reach & accountability) that must
   climb together; the stages of autonomy with the first deploy as the
   irreversibility inflection; three rules of staged governance; and the
   central argument — control is reversibility + review + scope, not
   per-command gating.

1. **[Documentation That Cannot Lie](01-documentation-that-cannot-lie.md)**
   Hand-maintained docs drift and become confidently wrong. Make the running
   system the source of truth, derive docs from an audited event stream, and
   run a detector that flags any claim no evidence backs.

2. **[Grounding the Agent](02-grounding-the-agent.md)**
   In-context memory is a cache with no invalidation. Ground every session
   in a queryable live source of truth, inject the right context *before* the
   agent reasons, and re-ground through compaction. Enforcement earned by
   evidence, not maximal by default.

3. **[The Trust Plane](03-the-trust-plane.md)**
   Don't hand an agent raw credentials. Route every action through a
   policy-enforcing, identity-scoped, audited plane; tier access by power and
   take the least-powerful path that reaches. Capability only on a reversible
   surface, under review.

4. **[Proving You Didn't Break It](04-proving-equivalence.md)**
   For migrations and refactors, "looks the same" isn't proof. Run old and
   new side by side on real input, diff observable behaviour on the
   intersection of their surfaces, and gate the cutover on accumulated
   evidence of equivalence.

5. **[Journey-First Design](05-journey-first-design.md)**
   The half of UI work that decides usability happens before any pixel —
   modelling the user, the job, and the decision points. Derive the screen
   from the journey, then critique it in a way that corrects for a model's
   over-optimism about its own work.

6. **[Deterministic UI](06-deterministic-ui.md)**
   Freestyle agent UI drifts. Make every surface trace to an authored spec
   and a shared design canon, and run a reconcile loop that verifies
   conformance and reports coverage. Conformance to intent ≠ equivalence to
   a prior system.

7. **[The Council](07-the-council.md)**
   A single model is a single point of failure for judgement. Consult several
   independent models and synthesise by weighing, not by majority vote.
   Reserve it for the calls that actually warrant the cost.

8. **[One Stack, Reproduced](08-the-self-coded-stack.md)**
   Agentic delivery multiplies services, so heterogeneity becomes the
   dominant cost. One canonical stack, shared conventions as versioned
   packages, image-first deploys driven by a release event.
   Reproducibility is the precondition for letting an agent ship.

9. **[Missions, Not Chats](09-missions-not-chats.md)**
   Ad-hoc chat doesn't scale or stay safe. Structure work as governed
   missions with a complete context bundle; spawn the right persona; verify
   on return; never build on unratified contracts. The orchestrator governs;
   it doesn't absorb the work.

10. **[The Tool Plane](10-the-tool-plane.md)**
    An agent is only as good and as safe as its tools. Treat the tool surface
    as infrastructure: own your critical providers, make every write emit an
    event, keep sessions durable behind a resilient gateway.

11. **[Identity and Secrets Without a Human in the Loop](11-identity-and-secrets.md)**
    If a fleet needs a human to paste a secret, it doesn't scale and doesn't
    audit. Scoped identity per actor, runtime secret delivery, service-to-
    service mutual auth, authorization by relationship rather than static
    config.

12. **[The Decision Trail](12-the-decision-trail.md)**
    When an agent acts on its own, the observability that matters isn't CPU and
    latency — it's *why* each action was allowed. Emit every decision (access,
    effect, human floor, parity, conformance) as a typed, correlated event; make
    "why was this allowed?" a single query; shadow before you enforce, put a
    clock on it, and alarm when the checks go silent.

13. **[Continuous Trust](13-continuous-trust.md)**
    Seeing every decision isn't the same as governing it. The authority to
    auto-proceed is a per-change-class balance that's *earned*, decays if
    unproven, and can be revoked in a single move; the judge is audited by
    something with no stake in the verdict; auto-proceeded decisions are sampled
    for human eyes, the gate is red-teamed on purpose, and the human floor runs
    on a clock.

---

*A note on what's here and not here: these essays are deliberately
de-positioned. They contain no employer or client material, no operational
specifics of any real system (no addresses, inventory, topology, or
credentials), and are framed throughout as personal engineering thinking
rather than a product. Every illustrative example is invented.*

---

Essays licensed under [CC BY 4.0](LICENSE).
