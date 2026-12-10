# Expedition XXVII — temporal graphs and endogenous observation

Date: 2026-12-03. Status: independent research note, not an accepted design, implementation or clinical result. Base: a0ab22be0cb54f323adf3b1bae2f26258926f8b9 (main). Prior handoff: [navigation only](https://github.com/thebookoftheway3/project-live/blob/docs/research-handoff/HANDOFF.md); archived frontier leads not relied on as evidence.

## Problem and scope

Can a richer temporal graph improve prediction or selective investigation over simpler models, under the same chronological information and costs? Separate three possible graph roles: provenance (raw dependencies and availability), probabilistic inference (statistical relationships, not necessarily causal), and scheduling (questions and dependencies). A graph representation does not imply a graph neural network or distributed service. A learned model is not a Bayesian posterior merely because it emits probabilities.

Relevant contracts: [R10, R13, R17–19, R27–30](../requirements/LEDGER.md), [LIVE-008/010/012/019/022](../BACKLOG.md), [D09/D10/D12/D18/D19](../PROJECT_DIRECTION.md), [system](../architecture/SYSTEM.md), [methodology](../METHODOLOGY.md), [adaptive perception graph proposal](../proposals/ADAPTIVE_PERCEPTION_GRAPH.md). ADRs 0001–0003 accepted; 0004/0005 still proposed according to decision index. No new ADR, interface or policy change proposed for acceptance here.

## Independent repository observations

Read handoff first, then inspected repository documentation, main tree and selected WP2 source through GitHub. Four WPs separate bench bridge, inference/attention, context and passive clients; no demonstrated full product integration. In [history.py](../../wp2-bayesian-voi-engine/src/project_live/history.py), view() uses a finite two-node toy trajectory, orders evidence by availability and ID, excludes post-cutoff evidence and skips overlapping leaves/dependence groups. It serializes detached immutable views, with no physiological forecast. This is a conservative toy reconciliation, not a general continuous-time estimator. The first-admitted evidence may win over a later more informative overlapping interpretation; whether this sacrifices useful information needs a controlled test, not automatic replacement. [pipeline.py](../../wp2-bayesian-voi-engine/src/project_live/pipeline.py) orders by availability, sequence and ID. The proposed adaptive graph explicitly requires comparison with static/rule-based/no acquisition alternatives. Neither the architecture nor code establishes that a graph learner is needed.

## Primary research evidence

1. Huang et al., *Temporal Graph Benchmark for Machine Learning on Temporal Graphs*, NeurIPS 2023. [Original proceedings PDF](https://papers.nips.cc/paper_files/paper/2023/file/066b98e63313162f6562b35962671288-Paper-Datasets_and_Benchmarks.pdf). Accessed primary PDF, inspected methods extracts and rendered pp. 9–10 (Tables 3–4), not a full replication. Chronological train/validation/test splits and multiple historical/random negatives improve link-ranking evaluation. Test NDCG@10 for node affinity, Table 4:

| Dataset | TGN | Persistence | Moving average |
| --- | ---: | ---: | ---: |
| trade | 0.374 | 0.855 | 0.823 |
| genre | 0.367 | 0.357 | 0.509 |
| reddit | 0.315 | 0.369 | 0.559 |
| token | 0.169 | 0.430 | 0.508 |

Counterexample to universal heuristic superiority: Table 3 flight link prediction, TGN 0.705 test MRR vs time-window EdgeBank 0.387; coin 0.586 vs 0.580. Several models exceeded GPU memory on medium/large datasets. Different tasks, metrics and regimes matter. These are authors' results, not LIVE benchmarks; biological networks absent from original dataset set. Streaming evaluation does not by itself establish delayed availability, authorization or calibration.

2. Che, Purushotham, Cho, Sontag and Liu, *Recurrent Neural Networks for Multivariate Time Series with Missing Values*, Scientific Reports 8, 6085 (2018). [DOI](https://doi.org/10.1038/s41598-018-24271-9). Original article indexed extracts and abstract accessible, direct publisher open failed and PMC full-page retrieval returned CAPTCHA. Reviewed extracts on masking, time since individual variables were measured and trainable input/hidden decays; did not audit result tables or reproduce model. Motivates missingness-aware prediction but does not demonstrate stability under changed observation policy. Decay toward a training mean is itself a model assumption; it could fail for persistent latent events. No inference about treatment or physiology.

## Executed independent counterexample: observation-policy shift

Let Y be a balanced binary synthetic state. M is whether a measurement was requested, not its value. Train under P(M=1|Y=1)=0.9 and P(M=1|Y=0)=0.1. Bayes gives q(1)=0.9 and q(0)=0.1. Freeze q, vary the selection mechanism, hold prevalence and all other assumptions fixed. Compare to constant q=0.5. Exact expectation of squared probability error (Brier score), not sampled, no fitting or patient data.

Reproduction (executed as python3 heredoc, Python 3.13.5; copy code into python3):

```python
from fractions import Fraction as F
for name,a,b in [('stable',F(9,10),F(1,10)),('independent',F(1,2),F(1,2)),('reversed',F(1,10),F(9,10))]:
    loss=sum(F(1,2)*(p if m else 1-p)*(q-y)**2 for y,p in [(1,a),(0,b)] for m,q in [(1,F(9,10)),(0,F(1,10))])
    print(name, float(loss), 'constant', 0.25)
    assert loss == {'stable':F(9,100),'independent':F(41,100),'reversed':F(73,100)}[name]
```

Actual stdout:
```text
stable 0.09 constant 0.25
independent 0.41 constant 0.25
reversed 0.73 constant 0.25
```

All three assertions passed. Stable observation policy makes missingness useful; changing it alone breaks the frozen predictor, even though prevalence is unchanged. This is an existence counterexample, not a model of real-world observation policies or evidence that all missingness is harmful. With known changed selection probabilities, correct Bayesian conditioning restores calibration in this toy; with unknown selection mechanism, the constant baseline can outperform the frozen predictor but may lose useful information. Selective acquisition can be informative, noninformative or misleading depending on mechanism. No induced observation gaps; purely mathematical.

## Transfer hypotheses and falsification

- Separate reason for acquisition (scheduled, triggered, human-requested, unavailable, denied, expired, unknown) from observation content; log only authorized metadata, including policy version and actual availability. Do not equate absence to a negative finding. Metadata retention itself requires permission.
- Distinguish event time, actual availability, target and execution time; derive influence duration/phase/horizon only under explicit model assumptions. A delayed result cannot affect a previously issued forecast, even if its event time is earlier. Availability can be consumer-specific.
- Compare no graph/persistence/rolling averages, finite state filter with delayed evidence, explicit temporal graph with matched features and learned graph model only if enough data. A flat pairwise model can capture interactions without a graph learner. A graph may help with relational generalization; the hypothesis is falsified for a workload if simpler models match it at lower cost.
- Experiment design for a future scoped implementation: known hidden states, equal observation streams/cutoffs for model comparison; fixed acquisition budgets and policy interventions for scheduler comparison; source dropout, late arrival, repeated history with hard negatives, policy reversal, shared-leaf correlations, and interacting signals. Freeze tuning and calibration on earlier windows. Compare Brier/log score, coverage and abstention, resource cost, time-to-correct hypothesis, and simulated interruption counts separately. Count unavailable results and failed runs. Include oracle access only as explicitly inadmissible leakage control. Do not treat simulated counts as human attention measured in life.
- Compare first-admitted overlap rejection with a joint likelihood oracle or conservative substitution using immutable new snapshots; no double counting or mutation. Retain null findings.

## Deferred leads (not audited)

XXVIII: asymmetric information and distributed decisions versus centralized nonstrategic estimator; compare decision loss under partial common knowledge, communication delay and local authority. Later: continuous-time irregular observation models, process-phase vs event-time benchmarks, acquisition-policy invariance, maintenance/active diagnosis and institutional games. Separate human factors from engineering; no claims about motives, attention returned or clinical performance in this pass.

## Validation and limitations

Local git clone failed (DNS could not resolve github.com). Main tree and selected code were inspected via connected GitHub API, not a full checkout; not all required long documents/ADRs were read line by line. No repository test suite, replay, setup, git diff --check, link checker, external benchmark reproduction, hardware or clinical tests run. The exact toy experiment above is the only executed experiment; the Python version differs from baseline CI. Relative links checked against known repository paths manually. No runtime, data, dependency, license, privacy, treatment or architecture contract change; research note only. No merger or deployment authorized. Revisit after independent review.
