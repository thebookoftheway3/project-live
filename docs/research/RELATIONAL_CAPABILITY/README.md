# Dynamics of relational capability in human–technology systems

**Status: exploratory research and funding preparation, 2026-12-03.** Not an accepted architecture, validated instrument, clinical protocol, funding award or novelty claim.

## 1. Abstract and significance

Assistance can improve immediate performance while changing the capabilities available in subsequent interactions. These changes may include learning, discovery of existing competence, skill displacement, complementary performance, reduced attention burden and vulnerability to technology transitions. We propose to study these jointly rather than assume that either independence or automation is inherently desirable.

Diabetes technology is an especially informative domain because sensing and protection can provide capabilities that cannot be reproduced by unaided human learning. Ordinary digital assistance offers a contrasting domain where transfer to independent problem solving may be feasible. Neither domain is a proxy for the other. The scientific question is independent of any product's success.

This proposal supports [R00 and R04](../../requirements/LEDGER.md) and the [project blueprint](../../../PROJECT_BLUEPRINT.md). It does not change any requirements, interfaces or safety boundaries.

## 2. Research questions

- RQ1: Does human adaptation concentrate around onboarding, continue during stable use, or occur in episodes following changing circumstances?
- RQ2: When does interaction discover existing competence, develop new competence, displace skills or generate complementary capability?
- RQ3: Which capabilities transfer to changed configurations, and which depend on particular sensing, feedback, coordination or protective functions?
- RQ4: Can immediate outcomes, attention costs, agency and future capability diverge?
- RQ5: Under what incentive structures does an assistance provider benefit from transferable capability rather than avoidable dependence?
- RQ6: Can reciprocal exploration discover useful strategies not initially represented by either participant, and what distinguishes this from ordinary instruction?

## 3. Prior art and novelty boundaries

Targeted preliminary literature check, not a systematic review. Abstract-level evidence unless specified. The following references establish precedents, not a claim that the proposed integration is unprecedented.

| Source | Supported contribution | Limit of transfer |
| --- | --- | --- |
| [Schipper 2021](https://doi.org/10.1016/j.jet.2021.105365), Discovery and equilibrium in games with unawareness | Play can change awareness of actions; discovery processes can reach self-confirming equilibria | Awareness is not executable competence |
| [Song & Zhao 2023](https://doi.org/10.1007/s00199-023-01497-x), Cooperative teaching and learning of actions | Private action sets expand through observation and bilateral teaching in finite repeated games | Examine assumptions about action acquisition, portability and payoff targets before extending |
| [Schipper 2022](https://doi.org/10.1257/mic.20170139), Strategic teaching and learning in games | Strategic influence on a learning opponent can benefit the teacher | Not evidence of commercial intent in any particular company |
| [Špinka et al. 2001](https://doi.org/10.1086/393866), Mammalian play: training for the unexpected | Hypothesis of flexible recovery developed through play and self-handicapping; 24 predictions reviewed | Functional hypothesis, not universal causal proof; no translation to treatment withdrawal |
| [Schank et al. 2023](https://doi.org/10.1016/j.neubiorev.2023.105349), Information and the Umwelt | Information-theoretic account and evolutionary simulation of social play | Simulation supports plausibility, not direct evidence of human capability transfer |
| [Skene et al. 2022](https://doi.org/10.1111/cdev.13730), guided play meta-analysis | 39 studies reviewed, 17 meta-analyzed (3,893 children); advantages for selected learning outcomes | Heterogeneous interventions; guided play has learning goals, unlike unrestricted reciprocal discovery |
| [Nadler & Chernyak-Hai 2014](https://doi.org/10.1037/a0034152), dependency/autonomy-oriented helping | Four experiments examine status, forms of help and competence perceptions | Not a study of older digital users or longitudinal skill transfer |
| [Bastani et al. 2025](https://doi.org/10.1073/pnas.2422633122), AI and mathematics learning | Candidate comparative evidence on assisted versus subsequent unassisted performance; article identity checked | Detailed effect estimates and analysis require extraction; education is not medical sensing |
| [Kovatchev et al. 2025](https://doi.org/10.1038/s41746-025-01679-y), AID co-adaptation | Full article inspected: 72 completers, six months, TIR 72% to 77%, HbA1c 6.8% to 6.6%; interactive replay combined with parameter optimization | Single-center, one AID platform, combined intervention cannot isolate human learning; persistence after additional intervention ended is not independence from AID |

Additional leads to verify before using as evidence: van Benthem, Theory of Play (10.3390/g2010052); Dugatkin and Bekoff, evolution of fair play (10.1016/S0376-6357(02)00120-1); Cunha and Heckman, technology of skill formation; Du et al., Assistance via Empowerment (NeurIPS 2020); Bainbridge, Ironies of Automation (10.1016/0005-1098(83)90046-8); scaffolding, adaptive expertise, transfer of learning, distributed cognition, joint cognitive systems, capability approach, cooperative control, switching costs and dynamic mechanism design. Verify exact bibliographic details, definitions, proofs and limitations.

The broad concepts of expanding action sets, strategic teaching, learning through play and autonomy-oriented assistance are established. Candidate contribution: characterize capability development and continuity across changing relationships under asymmetric information, attention constraints and strategic incentives. This may be an application or synthesis of existing mathematics rather than a new theorem.

## 4. Mathematical formulation (proposed)

Let X_t = (C_t, B_t, M_t, R_t, E_t), with human competence C, beliefs/awareness B, machine policy and resources M, learned coordination R, and environment E. Distinguish true feasible actions from perceived actions, and independently executable actions from jointly feasible actions. Represent capabilities by task-conditioned attainable outcomes under explicit time, effort, safety and information constraints rather than action counts.

A transition kernel P(X_{t+1} | X_t, a_H, a_M, w_t) represents learning, forgetting, discovery, coordination and exogenous change. Observations are partial and may be delayed. Machine policy can remain fixed while human adaptation continues. Physiology is a stochastic process, not presumed a strategic opponent. Provider and institution decisions can be modeled as strategic actions at a slower timescale.

Define V(x,m;D,b) as expected attainable task value under configuration m, task distribution D and resource/safety budget b. Report multiple outcome dimensions and user-defined goals; a scalar value is a modeling convenience, not a universal welfare measure.

- Independent capability: V with a specified ordinary baseline configuration, not necessarily absence of all technology.
- Relational capability: V under the current joint configuration; complementarity requires a stated comparison and cannot be inferred merely from improvement.
- Transfer: V after a specified replacement configuration, holding task distribution and budget comparable; report immediate transfer and recovery trajectory separately.
- Transition vulnerability: loss relative to continued configuration under matched assumptions, including probability, severity, duration and recovery cost. This is a counterfactual estimand, not an observed fact.

Toy incentive model: provider chooses execution or development, both with equal immediate benefit. Development increases transferable capability by delta and costs k more. Let discounted future revenue difference be Delta R, intrinsic value of capability development be alpha*delta, and other benefits be Delta G. Development is preferred in this restricted comparison if Delta R + alpha*delta + Delta G >= k. This is an accounting inequality, not a solved equilibrium. Allow human choice, provider competition, heterogeneous goals, uncertainty and learning costs before equilibrium analysis. Intrinsic reward is a hypothesis, not assumed universal; distinguish it from financial returns.

Compare fixed-action POMDP/control, stochastic games with state-dependent feasible actions, games with unawareness, and endogenous skill formation. Start with the simplest adequate representation. Test identifiability: identical observed behavior may arise from changed competence, beliefs, context, machine policy or preferences. Seek counterexamples and observational equivalences before claiming mechanisms.

## 5. Competing hypotheses

| Hypothesis | Discriminating evidence |
| --- | --- |
| Onboarding-only adaptation | Changes concentrated near adoption, stable later trajectory |
| Continuous adaptation | Within-person changes during stable technology use beyond measurement noise |
| Event-driven adaptation | Changes clustered around experiences or context shifts |
| Complementarity | Improved joint performance without corresponding independent improvement |
| Transferable learning | Improved performance on unfamiliar tasks or replacement interfaces under matched conditions |
| Configuration-specific learning | Improvement restricted to familiar configuration; recovery needed after change |
| Skill displacement | Decline in previously available capability, not merely reduced frequency of use |
| No meaningful change / heterogeneous trajectories | Stable or opposing individual patterns; retain null and adverse findings |

These mechanisms can coexist. Satisfaction, trust, confidence, dependence, competence and glycemic outcomes are not interchangeable. Reduced intervention frequency can reflect successful automation rather than skill loss.

## 6. Exploratory survey module

Candidate items for a future diabetes technology survey; no validated scale, recruitment or survey commitment. Include current, former and never-users with appropriate branching; record device/feature history, duration, reason for transitions, voluntary versus imposed changes, training and access. Avoid assuming all respondents want independent operation.

For current/former users: compared with before starting the specified technology, how has your ability changed to (1) anticipate glucose changes, (2) understand expected system behavior, (3) notice unexpected behavior, (4) manage unfamiliar situations, (5) explain a problem in your own words, (6) devote attention to non-diabetes activities? Use symmetric five-point change anchors plus unsure/not applicable. Separate confidence from demonstrated ability.

Ask when changes occurred: initial weeks, later gradual change, particular experiences, technology transition, no change, unsure; permit multiple selections and timing detail. Ask whether new management strategies became possible, and invite optional examples without identifiable details.

For natural transitions: which previously available abilities or protections were retained, lost, newly acquired or reconstructed? Distinguish loss of information/protection from loss of learned skill. Ask about recovery time, attention, valued activities and ability to choose or influence transition timing. Include positive, negative and neutral experiences.

Cognitive interviews, patient input, translation/back-translation, accessibility, response burden and measurement invariance precede fielding. Cross-sectional recall generates hypotheses, not causal estimates of continuous adaptation.

## 7. Research work packages and funding preparation

| Package | Proposed output | Gate |
| --- | --- | --- |
| A: Literature and novelty | Search protocol, evidence matrix, proof-level comparison, negative results | Independent critique; identify existing adequate frameworks |
| B: Formal model | Minimal examples, counterexamples, identifiability analysis and incentive conditions | Reproducible mathematical derivations; no assumed novelty |
| C: Empirical constructs | Cognitive interviews, survey module and pilot measurement plan | Ethics and feasibility review; construct validity and burden assessment |
| D: Longitudinal and comparative evaluation | Natural technology transitions, stable-use comparison, offline tasks and generic digital assistance contrast | Prespecified estimands, confounding/missingness sensitivity, pilot-based power |
| E: Synthetic engineering | Reproducible comparisons of fixed help, instruction, understanding-oriented interaction and no added assistance | Chronological evidence cutoffs, explicit uncertainty, attention and recovery metrics |
| F: Institutional continuity | Models of switching, portability, lifecycle and provider incentives | Alternative explanations, no unsupported attribution of motives |

Illustrative sequencing: A/B first, C after construct definition, D after feasibility and approvals, E can proceed independently on synthetic data, F alongside A/B. Funding needs include mathematical expertise, human factors, diabetes research, accessibility, statistics, patient participation, data stewardship and engineering. No budget or duration fixed until scope, staffing and eligible funding calls are assessed.

## 8. Evaluation and ethics

Use matched immediate task outcomes where possible; compare delayed retention, transfer to novel tasks, joint performance, attention burden, recovery, agency and error recognition. For longitudinal diabetes research consider baseline and repeated follow-ups (e.g. 2 weeks, 3, 6 and 12 months), with timing refined through pilot work. Separate observed outcomes from model counterfactuals. Control or stratify by baseline experience, education, access, context and technology features; assess selection, attrition and informative missingness. Report null, adverse and heterogeneous findings.

No experimental removal of established treatment or protective sensing. No pump commands, dosing recommendations, live treatment modification or patient recruitment in this proposal. Offline scenarios and synthetic replay are research methods, not clinical validation. Any human study requires appropriate independent ethics, consent, privacy and clinical governance. No private records in version control.

## 9. Next research pass

Search EconLit, Scopus/Web of Science, PubMed, PsycINFO, ACM and IEEE as access permits; record exact queries, dates, screening criteria and exclusions. Start with endogenous action sets, awareness versus skill, transfer and relational capability, then human automation coadaptation and provider incentives. Follow backward/forward citations; inspect full mathematical assumptions and seek results that make the proposed model redundant. Maintain a claim-to-source matrix with access level, evidence type and limitations. Publish corrections and failed hypotheses.

## 10. Review status

Initial funding-oriented outline only. Targeted public-source checks above are not exhaustive; no proof replication, survey validation, clinical study, funding application or code changes. No tests executed for this documentation-only proposal. Independent review remains necessary.
