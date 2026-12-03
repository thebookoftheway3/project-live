# Expedition XXVIII — local decisions, shared knowledge and deadlines

Date: 2026-12-03. Research only; base main a0ab22be0cb54f323adf3b1bae2f26258926f8b9. Follows the separately committed [XXVII research PR](https://github.com/thebookoftheway3/project-live/pull/25); does not depend on merging it.

## Problem

When edge perception has information unavailable to the central estimator before a deadline, which research tasks benefit from bounded local decisions, and which require coordination? Compare nonstrategic cooperative decision models first, not assume a game between a person and technology. Relevant: [R13/R17/R24/R26/R27](../requirements/LEDGER.md), [LIVE-012/019/021](../BACKLOG.md), [D12/D13/D14](../PROJECT_DIRECTION.md), [ADR 0001](../decisions/0001-modular-monolith-first.md), [modular principles](../architecture/PRINCIPLES.md). One logical belief owner remains the accepted architecture; local evidence acquisition does not imply multiple authoritative beliefs. No treatment action or expanded permissions.

## Original evidence

- Nayyar, Mahajan and Teneketzis, *Decentralized Stochastic Control with Partial History Sharing: A Common Information Approach*, IEEE TAC 58(7), 1644–1658 (2013), [DOI](https://doi.org/10.1109/TAC.2013.2239000), [author preprint](https://arxiv.org/abs/1209.1695). Publisher abstract/introduction and preprint abstract accessible; author-hosted PDF open failed. Under the paper's partial-history-sharing structure, a fictitious coordinator uses common information to choose mappings from local private information to actions; the transformed problem is a POMDP. This is a structural theorem for a cooperative control model, not an efficient implementation guarantee, not a result about strategic or human preferences. Full proof and assumptions not independently audited.
- Adams et al., *Results from NASA's Distributed Spacecraft Autonomy Project's Extended Mission on Starling*, 40th Small Satellite Conference, 2026, [NTRS 20260005696](https://ntrs.nasa.gov/citations/20260005696), [primary PDF](https://ntrs.nasa.gov/api/citations/20260005696/downloads/SmallSat2026-DSA-Results-Adams.pdf). Opened PDF and visually inspected pp. 2–3, abstract/selected text; no telemetry or replication. At a 1 Hz planning cadence spacecraft shared measurements and generated swarm plans locally, proceeding even when agreement was absent to avoid missing fleeting observations. Reported typical recovery of agreement: most cases <6 s, frequently 2 s (p. 2); not a worst-case bound. Original observation-capacity constraint was imposed to make the experiment nontrivial. Ground-programmed sequences sometimes consumed battery without observing a target phenomenon. Later work improved measurement fidelity and radio/network autonomy; p. 3 explicitly defers multipath correction maps and plans independent absolute TEC validation. Abstract reports repeated 10 MB file transfers despite 60-minute network outages; this is integrity/recovery evidence, not proof of timely information or optimal planning. The spacecraft could act on their hardware; this is not transferable authorization for LIVE to actuate anything. No claim that NASA validated clinical use or reduced human workload quantitatively.

Observation: a team can agree on an interpretation and still be wrong; a team can disagree temporarily and still usefully collect evidence. The permissibility of disagreement depends on consequences, resource coupling, rights and deadlines. Do not copy Starling's policy of proceeding without consensus indiscriminately.

## Executed toy experiment: acquisition deadline and coupling

Two synthetic workers independently have a local opportunity with probability 1/2 each. Each may take at most one measurement, only if locally eligible. No private data. Both have an identical cooperative objective, no strategic motives. Each measurement costs 3/5 abstract utility units (not measured compute or attention). Compare two worlds: independent tasks yield one unit per capture; shared task yields one unit total regardless of duplicate captures. This assumes duplicate capture provides no extra information; the opposite is possible when independent modalities reduce uncertainty. Decisions are made once. Compare local deterministic eligibility policies (both enabled, fixed priority enabling one, neither), a timely omniscient scheduler that can choose feasible actions after seeing both opportunities, and a deliberately strict wait-for-central-confirmation policy whose information arrives after both opportunities expire. The oracle is a benchmark, not an implementable policy. Central architecture with pre-authorized local acquisition could implement the local policy and avoid the wait.

Executed with Python 3.13.5, exact rational enumeration, all four equally likely states:

```python
from fractions import Fraction as F
from itertools import product
states=list(product((0,1), repeat=2)); c=F(3,5)
def utility(a,shared):
    n=sum(a)
    return (min(1,n) if shared else n)-c*n
for shared in (False,True):
    scores={p:sum(utility(tuple(x*y for x,y in zip(p,s)),shared) for s in states)/4 for p in states}
    oracle=sum(max(utility(a,shared) for a in states if all(x<=y for x,y in zip(a,s))) for s in states)/4
    print('shared' if shared else 'independent', 'both',scores[(1,1)],'priority',scores[(1,0)],'best',max(scores.values()),'timely_oracle',oracle,'late',0)
    assert (scores[(1,1)],scores[(1,0)],max(scores.values()),oracle)==((F(3,20),F(1,5),F(1,5),F(3,10)) if shared else (F(2,5),F(1,5),F(2,5),F(2,5)))
```

Actual stdout:
```text
independent both 2/5 priority 1/5 best 2/5 timely_oracle 2/5 late 0
shared both 3/20 priority 1/5 best 1/5 timely_oracle 3/10 late 0
```

Both assertions passed. When tasks are additive, local decisions match the timely omniscient scheduler at 0.4. When tasks are substitutes, uncoordinated action falls to 0.15 and a simple priority policy obtains 0.2; timely coordination achieves 0.3. Waiting past the deadline yields zero in both worlds by construction. Thus neither mandatory consensus nor unrestricted local acquisition dominates. This is an existence counterexample with deliberately chosen utilities and latency, not an estimate of LIVE performance. In a real system, hard budget/privacy constraints precede utility maximization, and the human's attention is not a freely spendable common resource.

## Transfer hypotheses and falsification

Keep a single authoritative belief, but evaluate whether some pre-authorized, local, non-actuating evidence tasks can run under bounded local deadlines while central admission/reconciliation remains availability- and permission-aware. No permission extension, hidden transmission, forced observation or assumption that local recording is free. Compare static local responsibility, centralized immediate/delayed scheduling, bounded conditional permissions, and no acquisition on identical synthetic workloads. Vary communication delay relative to opportunity lifetime, redundancy/complementarity, costs, privacy restrictions and shared budgets. Measure missed opportunities, duplicates, forbidden operations (must be zero), correctness at cutoff, resource cost, interruption count, and reconciliation cost. Actual human burden requires separate study. A graph or game-theoretic controller is unjustified if a deterministic allocation rule matches benefits under relevant cases.

Do not infer strategic behavior from asymmetric information alone. Cooperative control, separate preferences, and conflicting incentives are different mathematical models. Before physical/institutional game research, define players, available actions and observations, timing, outcome measures, and what would disprove the proposed model. Retain a nonstrategic baseline.

## Deferred leads

Full common-information proof, Witsenhausen signaling and nonclassical information structures; correlation-aware decentralized fusion; event-triggered sampling with communication costs; joint information gain of substitutable vs complementary queries; human refusal and consent as independent boundaries, not communication failures. Next XXIX: compare physical games with exogenous disturbances and adaptive but nonstrategic environments. No claim that a person or physiology is an adversary.

## Validation and limits

Standalone toy executed locally; no repository checkout (DNS failure in XXVII), repository suite, replay, git diff --check, automated link checking, source code change, device, hardware, real sensing, or clinical test. Relative links manually checked against main tree. Source access limits above; no full literature survey. Research document only, not an ADR or approved architecture change. No data, licence, dependency, privacy, treatment, deployment or control authority change.
