# Expedition XXIX — physical games, disturbance structure and transition validity

Date: 2026-12-03. Independent research record; not accepted design or validation. Base main a0ab22be0cb54f323adf3b1bae2f26258926f8b9 (verified before round). Prior rounds [XXVII](https://github.com/thebookoftheway3/project-live/pull/25) and [XXVIII](https://github.com/thebookoftheway3/project-live/pull/26) remain open and unmerged when checked. No dependency on merging them.

## Problem and alternatives

When does treating uncertainty as a mathematical adversary improve a system, and when does it unnecessarily restrict useful capability? A physical game can bound trajectories without asserting that nature or a person has opposing intentions. Compare:

- Exogenous stochastic disturbance / partially observable process: optimize expected decision loss under a declared probability law; assess calibration and tails separately.
- Bounded disturbance / minimax game: optimize worst outcome among admissible trajectories, given information timing; guarantees conditional on the uncertainty set and feasibility, not probabilities.
- Coupled disturbance / latent regime: model persistence, conservation, budgets or other physical dependencies if supported; do not combine incompatible worst cases or presume independence.
- Genuine strategic interaction: another agent selects actions based on information and objectives; requires independent evidence for the strategy and objectives. Adaptive dynamics do not imply this.

Relevant [R10/R13/R17/R18/R24/R26/R27/R28](../requirements/LEDGER.md), [LIVE-008/010/012/019/021/022](../BACKLOG.md), [D09/D12/D13/D18/D19](../PROJECT_DIRECTION.md), [system](../architecture/SYSTEM.md), [Surfer OS](../SURFER_OS.md), [methodology](../METHODOLOGY.md), [ADR 0001](../decisions/0001-modular-monolith-first.md). No change to contracts, permissions, independent treatment or actuation boundary.

## Primary engineering evidence: safe transitions are not implied by safe endpoints

Fridovich-Keil, Herbert, Fisac, Deglurkar and Tomlin, *Planning, Fast and Slow: A Framework for Adaptive Real-Time Safe Trajectory Planning*, ICRA 2018. [Author preprint v2 HTML](https://arxiv.org/html/1710.04731v2), sections III–VI, equations (1)–(8), proposition 1, figures 3 and 6–9 captions. Accessed full HTML and read relevant sections, not raw telemetry, code or a reproduction. The predecessor FaSTrack is cited in that paper; [authors' engineering account](https://bair.berkeley.edu/blog/2017/12/05/fastrack/) provides additional implementation context.

Offline Hamilton-Jacobi reachability bounds relative motion between simplified planner and physical tracker under bounded disturbances; online planning chooses among maximum-speed regimes. The adversarial planner is a mathematical construction, not a claim that the actual planner attempts evasion (section IV-B explicitly distinguishes these). Two individually invariant tracking sets do not imply a safe transition: a curvature-limited vehicle may have to leave its original orbit to reach a smaller one. This is a geometric counterexample in Fig. 3, not an observed crash. The authors compute a distinct switching bound and controller; for their decomposable point-mass example the bounds coincide, so additional switching machinery is not always necessary. Guarantee assumes sufficient sensing distance, static obstacles, correct bounded dynamics, and replanning in time; proposition 1 depends on these conditions. Speed refers to vehicle motion, not necessarily computation time.

Reported results, sections V-A/B: two decomposed 2D offline computations total 4 min 15 s; online planning typically well below one second in a moderately cluttered environment; hardware Crazyflie 2.0 with external motion capture approximately 235 Hz and radio controls at 100 Hz. Simulated LQR comparison leaves the computed bound; reachability-derived controller stays within it in the displayed run. Hardware demonstration reports remaining within the bounds during mode switches. No statistical reliability estimate or worst-case runtime established by this demonstration. Coupled high-dimensional reachability remains computationally difficult; authors defer moving obstacles and adaptive learned bounds. These are authors' results, not LIVE results.

Transfer hypothesis: transitions in observation coverage (e.g. home to nomadic, provider loss/recovery, evidence expiration) deserve separate evaluation from steady modes. Pending queries, expiry, consent, retained lineage, observation delay and policy/model validity can change at different times. Do not copy robot controllers or assume a physical safety envelope for physiology. A missing research observation need not imply a treatment failure. Test whether a simple static transition rule is sufficient before considering any reachability computation.

Complementary primary abstract: Fisac et al., *A General Safety Framework for Learning-Based Control in Uncertain Robotic Systems*, IEEE TAC 64(7), 2737–2752 (2019), [DOI](https://doi.org/10.1109/TAC.2018.2876389), [preprint abstract](https://arxiv.org/abs/1705.01292). Reports combining probabilistic learning with worst-case safety analysis and a quadrotor demonstration under external disturbance. The full PDF retrieval failed; ETH repository page retrieval failed, so claims are limited to abstract, not proof or quantitative methods. No inference that learning a tighter disturbance set automatically preserves guarantees.

## Primary mathematical evidence: conservatism can come from the uncertainty set

Goyal and Grand-Clément, *Robust Markov Decision Processes: Beyond Rectangularity*, Mathematics of Operations Research 48(1), 203–226 (2023), [DOI](https://doi.org/10.1287/moor.2022.1259), [preprint abstract](https://arxiv.org/abs/1811.00215). Publisher and preprint abstracts accessed. They motivate coupled transition-factor uncertainty because statewise uncoupled worst cases may yield conservative policies, and report tractable optimization under a particular factor rectangularity assumption. Full theorem, assumptions and computational study not audited. This does not justify assuming a smaller uncertainty set without evidence.

Counterweight: Grand-Clément, Si and Wang, *Tractable Robust Markov Decision Processes* (2024 preprint abstract, [arXiv 2411.08435](https://arxiv.org/abs/2411.08435)), reports limits to dynamic-programming tractability of nonrectangular sets and qualifications on reward structure. Abstract only, not a theorem audit. Do not generalize our small finite example to an efficient coupled robust MDP solver.

## Executed independent finite counterexample

Two synthetic observation opportunities; the primary observation fails in each slot if d_t=1. Before each slot, the research scheduler may buy a perfect independent backup at cost 3/5 abstract units. A missed observation costs 1. The backup is assumed perfect, authorized, instantaneous and independent of the primary disturbance; this is deliberately optimistic. After slot one the primary failure status is known with zero delay even if backup was used. No lookahead to d_2. Policy tuple (a,b0,b1) chooses initial backup a and second backup conditional on observed first failure b0/b1. All eight deterministic policies enumerated; no claim about randomized policies, strategic adversary timing, continuous dynamics, or physical safety.

Compare three probability distributions with identical marginal 10% failure probability in each slot: independent, mutually exclusive failures, and perfectly persistent/common-mode failures of the primary. Common-mode does NOT affect the ideal backup in this toy. Separately compare worst-case over at most one failure versus all four sequences (rectangular in time, not an assertion about exact robust-MDP rectangularity). Nature has no intent. Both worst-case criteria allow the relevant trajectories, with no probability attached. Loss is additive across time; risk preference is an explicit choice, not inferred from people.

Reproduction: python3 heredoc, Python 3.13.5, standard library only. Exact rational arithmetic:

```python
from fractions import Fraction as F
from itertools import product
S=list(product((0,1), repeat=2))
P=list(product((0,1), repeat=3))
c=F(3,5)
def loss(p,d):
    a,b=p[0],p[1+d[0]]
    return c*(a+b)+d[0]*(1-a)+d[1]*(1-b)
ind={d:F(1,10)**sum(d)*F(9,10)**(2-sum(d)) for d in S}
coupled={(0,0):F(4,5),(0,1):F(1,10),(1,0):F(1,10),(1,1):F(0)}
common={(0,0):F(9,10),(0,1):F(0),(1,0):F(0),(1,1):F(1,10)}
assert all(sum(dist[d]*d[i] for d in S)==F(1,10) for dist in (ind,coupled,common) for i in range(2))
def expected(p,dist):return sum(dist[d]*loss(p,d) for d in S)
def worst(p,states):return max(loss(p,d) for d in states)
C=[d for d in S if sum(d)<=1]
cases=[
    ('expected independent',lambda p:expected(p,ind),F(1,5),[(0,0,0)]),
    ('expected coupled',lambda p:expected(p,coupled),F(1,5),[(0,0,0)]),
    ('expected common-mode',lambda p:expected(p,common),F(4,25),[(0,0,1)]),
    ('minimax coupled',lambda p:worst(p,C),F(1),[(0,0,0),(0,1,0)]),
    ('minimax rectangular',lambda p:worst(p,S),F(6,5),[(1,1,1)]),
]
for name,f,value,policies in cases:
    v=min(map(f,P)); opt=[p for p in P if f(p)==v]
    print(name, v, opt); assert (v,opt)==(value,policies)
print('policy | expected iid | coupled | common | worst coupled | worst rectangular')
for p in [(0,0,0),(0,0,1),(0,1,0),(1,1,1)]:
    print(p,expected(p,ind),expected(p,coupled),expected(p,common),worst(p,C),worst(p,S))
assert [dist[(1,1)] for dist in (ind,coupled,common)]==[F(1,100),0,F(1,10)]
assert worst((0,0,0),S)==2
print('all eight assertions passed')
```

Actual stdout:
```text
expected independent 1/5 [(0, 0, 0)]
expected coupled 1/5 [(0, 0, 0)]
expected common-mode 4/25 [(0, 0, 1)]
minimax coupled 1 [(0, 0, 0), (0, 1, 0)]
minimax rectangular 6/5 [(1, 1, 1)]
policy | expected iid | coupled | common | worst coupled | worst rectangular
(0, 0, 0) 1/5 1/5 1/5 1 2
(0, 0, 1) 1/4 13/50 4/25 8/5 8/5
(0, 1, 0) 13/20 16/25 37/50 1 2
(1, 1, 1) 6/5 6/5 6/5 6/5 6/5
all eight assertions passed
```

Earlier exploratory run without common-mode also passed six assertions. Final run extends it, not independent replication. Results: same marginal reliability, but both-slot outage probabilities 1%, 0%, 10%. Under persistence the first failure makes backup worthwhile for the next slot, whereas under independence it does not. Worst-case policy shifts from never backup (tied with one conditional policy) to always backup when the model allows simultaneous trajectory failures; the former's worst loss doubles from 1 to 2 if the assumed constraint is wrong. The latter costs six times the risk-neutral optimum under the independent law (1.2 vs 0.2), but solves a different objective; not evidence that minimax is bad. Loss includes backup cost and missed evidence, so it is not a safety metric. Never use these toy values for care decisions.

## LIVE-specific transfer and falsification

At pinned main, inspected [detector_health.py](../../wp2-bayesian-voi-engine/src/detector_health.py) (explicit unknown for stale/unknown age), [voi_attention_gate.py](../../wp2-bayesian-voi-engine/src/voi_attention_gate.py) (finite EVSI and deterministic synthetic prompt budget), [surfer_session.py](../../wp2-bayesian-voi-engine/src/surfer_session.py) (pending prompt expiry and explicit preemption). These are bounded research mechanisms; no joint disturbance distribution, mode-transition performance or human-burden validation is established by these observations. No changes proposed to these files.

- Evaluate synthetic acquisition using independent, burst/persistent, common-source and bounded-budget dropout with matched marginal reliability; delayed/unavailable failure indicators and backup corruption must be included. Test a deliberately misspecified disturbance family and report envelope violations, not just average scores.
- Compare no query, fixed cadence, finite-state filter/conditional acquisition, worst-case constrained policies and calibrated risk-sensitive alternatives. Keep permission and non-actuation constraints hard; do not make them utility tradeoffs. Measure prospective proper scores, deadline misses, unresolved ambiguity, abstention, resource use and separately interruption counts; toy costs are not measured attention.
- Transition evaluation: test in-flight queries, old/new coverage, revoked/expired evidence, overlapping dependencies and mode return. Verify immutable cutoff and snapshot semantics, bounded/cancelled work, no forbidden acquisition, explicit unknown. Baseline simple state machine before complex switching models. Reject a richer method if simpler baselines match it on the target workload under matched costs; reject tighter uncertainty bounds if held-out admissibility or model assumptions fail.
- Maintain distinction among probability calibration, worst-case certificate, model-validity monitoring, and hard authority boundaries. A narrower uncertainty interval is not necessarily a more valid one. If the set is unsupported, report uncertainty and abstain from a claim rather than invent a guarantee.

## Deferred leads

XXIX follow-ups: physical active diagnosis, dual control and whether information-seeking actions change the process; empirical disturbance identification and nonstationarity; rare-event validation; compare formal reachability with simple discrete transition oracles. XXX institutional game: waiting, costs of coordination, authority and genuine conflicting objectives versus exogenous queues/service delays; include beneficial cooperation, common-interest baseline and nonstrategic explanations. Do not treat people as disturbances or infer motives from observed waiting. Audit Helgesson's thesis before reliance. XXXI mechanism design remains separate.

## Validation / limits

Verified main SHA and prior PR states through GitHub. Local command `git ls-remote https://github.com/thebookoftheway3/project-live.git HEAD` failed (exit 128: could not resolve host github.com). Executed standalone exact enumeration above (exit 0; eight assertions passed). Repository suite, replay, setup, git diff --check and automated link checks not run; relative links checked against existing paths. No clinical/device tests or actual human observations. Main research note only: no runtime, contracts, dependency, license, privacy, treatment, authority, deployment or merge changes. Primary source access depth recorded above. Independent review needed.
