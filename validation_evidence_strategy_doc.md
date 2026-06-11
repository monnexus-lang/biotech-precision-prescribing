# Validation & Evidence Strategy Doc

## 1. Document Purpose
This document defines how the company will prove that the product is credible, clinically useful, safe enough to evaluate, and commercially meaningful.

For this company, validation is not a side activity.
It is a core asset.

This document exists to answer:
- what exactly must be proven?
- in what order should it be proven?
- what type of evidence matters to each stakeholder?
- how do we validate in a way that fits an NHS-aware adoption path?
- how do we avoid overclaiming while still building a strong company?

---

## 2. Core Principle
We are not trying to prove “our AI is smart.”

We are trying to prove that our decision support system can improve or meaningfully support antidepressant prescribing decisions in a way that is:
- clinically plausible
- useful in real workflow
- safe to evaluate
- explainable enough to trust
- operationally relevant
- economically meaningful over time

That means our evidence strategy must go beyond model accuracy.

---

## 3. Why Validation Matters So Much Here
This company operates in a domain where:
- clinical decisions affect patient safety and outcomes
- NHS adoption depends on trust and usefulness
- buyers will care about cost-effectiveness and workflow fit
- clinicians will reject black-box tools without credible rationale
- regulators and governance bodies will care about claims, risk, and safety boundaries

So the company’s real defensibility will come from:
- validated usefulness
- real-world clinical credibility
- workflow proof
- health-economic logic
- disciplined evidence generation

---

## 4. Validation Objectives
We need to validate across five layers.

### Layer 1 — Technical validity
Can the system generate a clinically plausible recommendation from the available patient data?

### Layer 2 — Clinical validity
Are the recommendations aligned with evidence, clinician reasoning, and patient-specific prescribing logic?

### Layer 3 — Workflow validity
Can clinicians use the system quickly and appropriately in a real prescribing moment?

### Layer 4 — Outcome relevance
Does the tool appear capable of improving treatment fit, reducing failed prescribing cycles, or reducing avoidable harm?

### Layer 5 — Commercial/system relevance
Does the product create enough value for an NHS-facing buyer, provider, or partner to care?

---

## 5. Evidence Strategy Philosophy
We should build evidence in a staged sequence.

We do **not** start with giant real-world claims.
We start by proving increasingly stronger things in the right order.

### Correct sequence
1. recommendation plausibility
2. clinician usefulness and trust
3. pilot workflow fit
4. early outcome signal
5. stronger real-world evidence
6. health-economic and adoption case

This sequence reduces risk and keeps claims disciplined.

---

## 6. What Exactly Must Be Proven
### A. The recommendation makes sense
The output must be clinically plausible and logically defensible.

### B. The recommendation is understandable
A clinician must be able to interpret the result quickly.

### C. The recommendation is useful
The tool must reduce uncertainty, save thinking time, or improve confidence in prescribing decisions.

### D. The product fits workflow
Use must not feel burdensome or unrealistic.

### E. The tool may improve decision quality
There must be evidence that the recommendation could reduce mismatch, switching, avoidable side effects, or suboptimal initial choice.

### F. The value story is real
There must be a believable case for operational or cost benefit in NHS-aware settings.

---

## 7. Stakeholder-Specific Evidence Requirements
Different stakeholders will care about different proof.

### Clinicians care about:
- plausibility
- explanation quality
- safety signals
- relevance to real cases
- whether it helps at the moment of decision

### NHS providers / trusts care about:
- workflow fit
- quality improvement potential
- patient safety relevance
- resource use implications
- practical implementation burden

### Pharma partners care about:
- stratification value
- response prediction logic
- evidence rigor
- reproducibility

### Investors care about:
- wedge credibility
- defensibility
- evidence compounding potential
- pathway to adoption and revenue

### Future governance / regulatory stakeholders care about:
- claim discipline
- safety boundaries
- auditability
- validation rigor
- responsible deployment posture

---

## 8. Validation Sequence
### Phase 1 — Internal logic and plausibility validation
Goal: ensure the product generates clinically sensible outputs before external testing.

#### What we test
- logic consistency
- recommendation ranking behavior
- avoid/caution rule quality
- dose guidance appropriateness where included
- explanation coherence
- confidence expression quality

#### Key question
Does the product behave sensibly on representative patient cases?

#### Outputs of this phase
- cleaned logic framework
- edge case review
- internal case library
- known failure modes list

---

### Phase 2 — Retrospective case validation
Goal: test the system against historical or existing cases to assess plausibility and potential value.

#### What we test
- whether recommendations align with better-fit options retrospectively
- whether flagged risks map sensibly to known issues
- whether prior poor-response/intolerance patterns would have been captured
- whether the system shows useful differentiation across patient cases

#### Key question
Would this tool have produced a more informed recommendation than standard trial-and-error in a meaningful subset of cases?

#### Outputs of this phase
- retrospective performance summary
- case-based insight report
- areas where the recommendation engine is strong or weak

---

### Phase 3 — Expert clinician review validation
Goal: establish whether prescribing experts consider the outputs credible and useful.

#### What we test
- recommendation plausibility
- rationale quality
- trustworthiness
- usefulness in decision-making
- concerns about overreach or missing nuance

#### Key question
Do clinicians believe this tool is relevant and usable enough to pilot?

#### Outputs of this phase
- expert review scorecards
- recommendation refinement feedback
- trust and explanation improvement plan

---

### Phase 4 — Workflow / usability pilot
Goal: determine whether the product can fit into the real prescribing workflow.

#### What we test
- time burden
- ease of case entry
- ease of recommendation interpretation
- whether the output changes or supports clinician thinking
- whether the interface feels realistic in a time-constrained setting

#### Key question
Can this product fit a real prescribing moment without becoming operational drag?

#### Outputs of this phase
- usability metrics
- workflow friction map
- clinician feedback report
- product refinement priorities

---

### Phase 5 — Controlled pilot for decision impact
Goal: evaluate whether the product meaningfully influences antidepressant prescribing decisions in appropriate cases.

#### What we test
- recommendation influence rate
- accepted vs rejected suggestions
- reasons for acceptance/rejection
- clinician confidence effects
- decision consistency effects

#### Key question
Does the tool have real decision-support value beyond looking interesting?

#### Outputs of this phase
- decision impact analysis
- adoption readiness insights
- evidence package for next-stage expansion

---

### Phase 6 — Early outcome and health-economic evidence
Goal: begin building the case for system value, not just recommendation quality.

#### What we test
- switching reduction
- adverse-effect related discontinuation reduction
- time to effective treatment signals
- clinician time or pathway efficiency signals where feasible
- cost-relevance proxies

#### Key question
Could this tool create enough patient and operational value to matter to NHS-facing buyers?

#### Outputs of this phase
- early clinical utility indicators
- preliminary health-economic narrative
- stronger commercialization support materials

---

## 9. Evidence Types We Need
### A. Logic evidence
Proof that recommendations are driven by structured, defensible logic.

### B. Case-based evidence
Representative patient cases showing how the system reasons and differentiates.

### C. Expert review evidence
Clinician assessment of plausibility, trust, and usefulness.

### D. Usability evidence
Proof that the tool is readable, fast, and workflow-compatible.

### E. Decision-impact evidence
Proof that clinicians change or refine thinking because of the product.

### F. Outcome evidence
Signals that patient care may improve through better treatment fit.

### G. Economic evidence
Evidence that reducing failed cycles, avoidable harm, or inefficiency may produce system value.

---

## 10. MVP Validation Questions
For the antidepressant MVP, we should explicitly test these questions:

1. Does the recommendation feel clinically sensible on representative cases?
2. Does the rationale increase trust?
3. Can clinicians understand the output in under 30 seconds?
4. Does the product fit the prescribing moment for initiation or early switch?
5. In retrospective review, does the system identify problems that standard trial-and-error missed?
6. Does the system appropriately qualify low-confidence cases?
7. Are clinicians willing to use it again?
8. Is there an early story for reduced switching, better fit, or safer prescribing?

---

## 11. Metrics Framework
### A. Technical / logic metrics
- percentage of cases generating complete recommendation output
- logic consistency rate across repeated test cases
- percentage of cases with explainable rationale attached
- frequency of conflicting signal scenarios

### B. Clinical plausibility metrics
- clinician-rated plausibility score
- clinician-rated recommendation quality score
- proportion of recommendations judged acceptable
- proportion of recommendations judged unsafe / misleading

### C. Usability metrics
- average case input time
- average recommendation interpretation time
- ease-of-use rating
- clarity rating
- workflow fit rating

### D. Decision impact metrics
- recommendation acceptance rate
- recommendation influence rate
- rate of changed medication consideration after viewing output
- clinician confidence change score

### E. Early clinical utility metrics
- medication switching reduction proxy
- avoidable mismatch detection rate
- adverse-effect risk flag usefulness
- time-to-fit-treatment proxy

### F. NHS / system value metrics
- clinician-perceived time saving
- pathway friction reduction signal
- safety relevance score
- qualitative quality-improvement value

---

## 12. Retrospective Validation Design
### Purpose
Use historical or pre-existing case data to test how the product would have behaved.

### What we compare
- system recommendation vs actual treatment chosen
- system risk flags vs known issues encountered
- system ranked options vs patient treatment history and outcomes where available

### What we want to learn
- whether the product can identify poor-fit choices retrospectively
- whether it could have reduced obvious trial-and-error in some cases
- where the logic performs poorly

### Important caution
Retrospective validation is valuable, but it is not enough alone.
It is a bridge to clinician trust and pilot readiness, not the final proof.

---

## 13. Expert Review Design
### Participants
Small set of relevant clinicians with prescribing experience in antidepressants.

### Review structure
- provide representative de-identified patient cases
- show tool recommendation
- ask expert to rate plausibility, usefulness, trust, and concerns
- gather disagreement reasons in structured form

### Questions to ask
- Is this recommendation clinically reasonable?
- Is the rationale sufficient?
- What would make you trust this more?
- Would this influence your decision?
- What feels missing or risky?

### Output
A structured expert feedback evidence pack.

---

## 14. Workflow / Usability Evaluation Design
### Goal
Prove that the product works at the point of care, not just in theory.

### What to observe
- time to enter case
- time to read output
- confusion points
- whether users ignore key sections
- whether recommendations feel too dense or too shallow

### What to measure
- completion rate
- time burden
- satisfaction
- trust
- repeat-use willingness

### Key principle
A product that is clinically smart but operationally awkward will fail in NHS-aware environments.

---

## 15. Decision-Impact Pilot Design
### Goal
See whether the tool changes or strengthens prescribing decisions in real or simulated workflow.

### What to capture
- before-viewing intended choice
- after-viewing choice or ranked preference
- whether the recommendation changed the clinician’s thinking
- why they accepted or rejected the tool output

### Why this matters
This gives stronger evidence than simple liking scores.
It tells us whether the product actually moves decisions.

---

## 16. Early Health-Economic Evidence Strategy
### We should not force a full economic model too early.
But we should start building the logic.

### Economic questions to support later
- could better first-fit prescribing reduce repeat appointments?
- could it reduce switching burden?
- could it reduce adverse-event related costs?
- could it reduce pathway inefficiency in mental health services?

### Early economic evidence can include
- fewer prescribing cycles in modeled scenarios
- fewer failed medication attempts in retrospective analysis
- clinician estimates of time/value impact
- qualitative operational improvement data

---

## 17. NHS-Aligned Evidence Strategy
Because NHS relevance is central, our evidence must answer more than “is the model good?”

We eventually need to show:
- real workflow fit
- safety-conscious design
- useful support in constrained clinical settings
- plausible cost-effectiveness story
- quality-improvement relevance

### NHS evidence mindset
The product should be able to support the case that it is:
- useful
- safe to evaluate
- operationally realistic
- worth paying attention to

---

## 18. Claim Discipline Framework
We must separate what we can say now from what we may say later.

### Early-stage allowed claims
- supports antidepressant prescribing decisions
- incorporates pharmacogenomic and clinical context
- provides explainable ranked recommendations
- may help identify better-fit or cautionary options

### Claims to avoid early
- guarantees better patient outcomes
- predicts response with high certainty in all cases
- replaces clinician judgment
- universally reduces costs without evidence

### Strategic rule
Claims should mature only as the evidence matures.

---

## 19. Risks in the Evidence Strategy
### Risk 1 — Measuring the wrong thing
If we focus only on model outputs and not real decision value, we produce weak evidence.

### Risk 2 — Overclaiming too early
This damages trust and future adoption.

### Risk 3 — Noisy clinical domain
Antidepressant response is complex; evidence design must reflect that.

### Risk 4 — Poor workflow evidence
Even a smart tool will fail if real-world usability is weak.

### Risk 5 — Weak stakeholder translation
Evidence must be packaged differently for clinicians, NHS stakeholders, and investors.

---

## 20. Evidence Deliverables We Should Build
Over time, this strategy should generate a set of reusable company assets.

### Deliverable set
- internal validation memo
- retrospective case study pack
- clinician expert review report
- pilot usability report
- decision-impact report
- early health-economic narrative memo
- NHS-facing evidence summary
- investor evidence narrative summary

These are not academic extras.
They are company-building assets.

---

## 21. Validation Gate Framework
The company should not advance to broader claims or scale phases unless it passes clear gates.

### Gate 1 — Plausibility gate
Can we generate sensible recommendations consistently?

### Gate 2 — Trust gate
Do clinicians find the output credible enough to evaluate further?

### Gate 3 — Workflow gate
Can the product fit into the prescribing process without unacceptable friction?

### Gate 4 — Decision-value gate
Does the tool actually affect or support decisions meaningfully?

### Gate 5 — Utility gate
Is there enough signal of outcome or operational value to justify scaling effort?

This gate logic protects us from premature scale.

---

## 22. Recommended Immediate Validation Priorities
For the current MVP, our first priorities should be:

1. build a representative case library
2. stress-test recommendation logic on those cases
3. create a clinician review protocol
4. define retrospective validation criteria
5. design usability testing structure
6. define decision-impact measurement method

These are the evidence foundations under the product.

---

## 23. Final Strategy Summary
The company’s evidence strategy should be staged, disciplined, and NHS-aware.

We are not trying to jump from prototype to giant clinical claims.
We are trying to compound trust.

The correct progression is:
- plausible recommendations
- trusted recommendations
- usable recommendations
- decision-influencing recommendations
- outcome-relevant recommendations
- economically meaningful recommendations

That is how this product becomes a real company rather than just an interesting