# Recommendation Engine Logic Map

## 1. Purpose
This document defines the core decision logic for the MVP recommendation engine.

Its purpose is to answer:
- what factors drive the antidepressant recommendation?
- in what order should those factors be evaluated?
- what logic produces recommend / consider / avoid outputs?
- how do we keep the engine explainable, clinically plausible, and NHS-aware?

This is the beginning of the actual product engine.
It is not final clinical truth and it is not a production-grade medical rulebook.
It is the founder-grade logic architecture for the first prescribing support prototype.

---

## 2. Core Engine Objective
The engine must help answer one narrow question:

> For this patient, which antidepressant options appear most suitable, which should be deprioritized or avoided, and is there any reason to adjust starting-dose thinking based on available genetic and clinical context?

The engine is not trying to:
- diagnose depression
- design full treatment plans
- predict all psychiatric outcomes
- replace clinician judgment

It is a **prescribing decision-support engine**.

---

## 3. Core Design Principles
### Principle 1 — Safety before preference
The engine should eliminate or downgrade poor-fit options before it tries to optimize among good-fit options.

### Principle 2 — Explainability over black-box elegance
Every meaningful output should be explainable in plain clinical language.

### Principle 3 — Conservative confidence
When data is incomplete or conflicting, the engine should qualify output rather than pretending certainty.

### Principle 4 — Clinical practicality
The logic should use data that can realistically exist in care settings.

### Principle 5 — Decision support, not automation
The engine ranks and flags; it does not prescribe autonomously.

---

## 4. Engine Input Categories
The MVP engine should ingest six main categories of patient information.

### A. Pharmacogenomic profile
Examples:
- metabolism phenotype relevant to included antidepressants
- selected marker-based flags in MVP scope

### B. Prior antidepressant history
Examples:
- medication previously tried
- good response / partial response / non-response / unknown
- intolerance / side effects
- reason for discontinuation

### C. Current medication environment
Examples:
- active medication list
- interaction burden
- duplication or high-risk combinations

### D. Core clinical context
Examples:
- age
- selected comorbidities
- liver/kidney impairment flags where relevant
- seizure-related caution if relevant

### E. Current prescribing situation
Examples:
- first antidepressant initiation
- switching due to side effects
- switching due to non-response
- switching due to partial response

### F. Data completeness / confidence signals
Examples:
- missing pharmacogenomic data
- incomplete prior history
- uncertain side-effect history
- missing key medication information

---

## 5. Logic Layer Architecture
The recommendation engine should run in ordered layers.

## Layer 1 — Eligibility and data sufficiency check
### Purpose
Determine whether enough information exists to produce a meaningful recommendation.

### Questions
- Are minimum required fields present?
- Is the medication history usable enough?
- Is the pharmacogenomic input available if required for the case?
- Is the current medication list known?

### Outputs
- proceed normally
- proceed with limited-confidence output
- insufficient data for robust recommendation

### Example rationale
“Recommendation support limited because prior antidepressant response history is incomplete.”

---

## Layer 2 — Hard caution / exclusion logic
### Purpose
Identify options that should be strongly downgraded, flagged, or excluded from the top tier.

### Logic types
- known prior intolerance to the same drug
- severe or major interaction concern
- strong metabolism-related mismatch flag
- major safety concern based on included comorbidities or risk flags
- obvious class re-use after clear documented non-response where appropriate

### Output effect
- mark as avoid
- mark as strong caution
- remove from top recommendation set

### Example rationale labels
- prior intolerance
- interaction concern
- metabolism mismatch
- safety concern
- poor prior fit

---

## Layer 3 — Dose sensitivity logic
### Purpose
Determine whether standard starting-dose thinking should be adjusted.

### Inputs affecting this layer
- metabolism phenotype
- age-related caution
- liver/kidney impairment where relevant
- interaction-related exposure risk
- prior intolerance suggesting sensitivity

### Output effect
- standard starting-dose guidance
- consider lower starting dose
- use caution with usual dose approach
- limited dose guidance due to incomplete information

### Important note
The MVP should only offer dose adjustment guidance where the logic is reasonably defensible.
When not strong enough, it should stay conservative.

---

## Layer 4 — Prior response and treatment history logic
### Purpose
Use the patient’s own medication history to improve fit.

### Positive signals
- previously tolerated medication class
- prior partial benefit without major intolerance
- no meaningful adverse issues with similar option

### Negative signals
- clear non-response to same agent
- poor tolerance to same agent
- severe side-effect pattern relevant to similar option
- repeated failed use of similar option where clinically meaningful

### Output effect
- upgrade ranking
- downgrade ranking
- avoid recommendation
- explanation note added

### Strategic importance
This is one of the strongest non-genetic value layers because it reflects the patient’s actual lived treatment history.

---

## Layer 5 — Interaction and medication environment logic
### Purpose
Check whether the current medication environment makes certain antidepressants a better or worse fit.

### Logic examples
- known interaction burden
- higher caution where current medication increases adverse-effect risk
- downgrade options likely to create problematic complexity
- upgrade cleaner-fit options when clinically reasonable

### Output effect
- caution flag
- avoid flag
- ranking downgrade
- ranking upgrade for simpler/fewer-risk option

### Explanation style
“Downgraded due to interaction burden with current medication profile.”

---

## Layer 6 — Clinical context fit logic
### Purpose
Use selected patient context to improve appropriateness.

### Inputs
- age
- selected comorbidity flags
- organ function caution flags where included
- seizure-related or other specific safety-relevant flags within scope

### Output effect
- caution or avoid
- ranking adjustment
- dose caution note

### Important discipline
Do not overload the MVP with every possible clinical nuance.
Only include high-value context variables that materially influence recommendation quality.

---

## Layer 7 — Ranking logic
### Purpose
Order the remaining viable options into:
- recommend
- consider
- avoid / caution

### Ranking should reflect a weighted blend of:
- safety fit
- metabolism fit
- prior history fit
- interaction cleanliness
- clinical context fit
- confidence in available data

### High-level ranking categories
**Tier 1 — Recommend**
Best-fit options with acceptable safety, reasonable logic support, and no major exclusion factors.

**Tier 2 — Consider**
Potentially usable options with some limitations, weaker support, or less favorable fit.

**Tier 3 — Avoid / Use caution**
Options with meaningful reasons to deprioritize, avoid, or only use with explicit caution.

---

## Layer 8 — Explanation generation logic
### Purpose
Convert engine decisions into clinician-readable reasoning.

### The explanation should state:
- what was favored
- what was penalized
- what is uncertain
- why the dose note exists if present

### Explanation structure
- primary driver
- secondary driver
- caution if relevant
- confidence qualifier if relevant

### Example
“Recommended higher due to better metabolism fit, cleaner interaction profile, and no prior intolerance history. Confidence is moderate because previous treatment history is incomplete.”

---

## Layer 9 — Confidence logic
### Purpose
Express how strong or limited the recommendation support is.

### Confidence should depend on:
- data completeness
- agreement between logic layers
- presence of conflicting signals
- number of strong caution factors
- clarity of ranking separation

### Suggested confidence categories
- Higher support
n- Moderate support
- Limited support

### Examples of lower confidence situations
- incomplete prior treatment history
- missing or uncertain pharmacogenomic input
- multiple conflicting clinical signals
- limited differentiation between remaining options

---

## 6. Core Scoring Concept
The MVP does not need a complex ML score first.
It can use a transparent structured scoring model.

### Suggested scoring buckets
Each candidate antidepressant gets evaluated across five buckets:

1. **Safety fit**
2. **Metabolism fit**
3. **History fit**
4. **Interaction fit**
5. **Clinical context fit**

### Scoring direction
- strong positive
- mild positive
- neutral
- mild negative
- strong negative

### Simple founder-grade rule
A strong negative in safety or hard caution logic should outweigh multiple weak positives elsewhere.

This prevents the engine from recommending “interesting but risky” options too easily.

---

## 7. Candidate Evaluation Framework
For each candidate medication, the engine should generate an internal logic profile like this:

### Candidate profile template
- safety fit: positive / neutral / negative
- metabolism fit: positive / neutral / negative
- prior history fit: positive / neutral / negative
- interaction fit: positive / neutral / negative
- clinical context fit: positive / neutral / negative
- dose note: standard / lower / caution / unclear
- confidence contribution: strong / moderate / weak

This template makes the engine auditable and explainable.

---

## 8. Output Structure
The engine should produce outputs in this order:

### A. Primary recommendation
Top-ranked antidepressant option with short explanation.

### B. Secondary options
1–2 alternatives with short rationale.

### C. Avoid / caution section
Options that should be avoided or deprioritized, with reasons.

### D. Starting-dose guidance note
Standard / lower / cautious start where justified.

### E. Confidence statement
Higher / moderate / limited support.

### F. Key driver summary
Short summary of the main factors that shaped the result.

---

## 9. Reason Labels Library
The engine should use a standardized explanation library so outputs stay consistent.

### Positive reason labels
- better metabolism fit
- prior tolerance support
- cleaner interaction profile
- favorable clinical context fit
- fewer caution signals

### Negative reason labels
- prior intolerance
- poor prior response fit
- interaction concern
- metabolism mismatch
- safety concern
- dose sensitivity concern
- limited supporting data

This will help both consistency and future UI design.

---

## 10. Edge-Case Handling Logic
### Case type 1 — Missing genetics
If pharmacogenomic data is missing, the engine should still provide a limited-support clinical-context recommendation where possible, but clearly state reduced confidence.

### Case type 2 — No prior treatment history
The engine should rely more on safety, interactions, and metabolism, while flagging that history-based fit is unavailable.

### Case type 3 — Conflicting signals
If a drug has strong metabolism fit but major interaction concern, safety/interaction should dominate and confidence should reduce.

### Case type 4 — Weak differentiation
If multiple options look similar, the engine should avoid false precision and present a conservative ranked set.

### Case type 5 — Highly incomplete case
The engine should qualify output strongly or decline robust ranking if the minimum safe logic threshold is not met.

---

## 11. Suggested Recommendation Order of Operations
The engine should process each case in this sequence:

1. check minimum data sufficiency
2. create candidate antidepressant list
3. apply hard caution / exclusion logic
4. apply dose sensitivity logic
5. apply prior treatment history logic
6. apply interaction logic
7. apply clinical context logic
8. score and rank remaining candidates
9. generate recommend / consider / avoid tiers
10. generate explanation summary
11. assign confidence level

This order keeps the engine clear and auditable.

---

## 12. What Makes a Medication a Top Recommendation
A medication should rise to the top only if it has:
- no major exclusion or hard caution issues
- acceptable metabolism fit
- acceptable interaction profile
- no strong negative prior history signal
- no major context-based safety problem
- enough support to justify recommendation over alternatives

This prevents shallow ranking logic.

---

## 13. What Automatically Downgrades a Medication Hard
Strong downgrade triggers should include:
- documented prior intolerance
- strong interaction problem
- major metabolism mismatch for included use case logic
- strong safety concern in available clinical context
- repeated poor-fit history where relevant

These are “red weight” factors and should not be easily overridden by weak positives.

---

## 14. MVP Engine Boundaries
The MVP engine will:
- rank candidate options
- explain why
- qualify uncertainty
- flag caution and avoid logic
- support starting-dose thinking conservatively

The MVP engine will not:
- guarantee efficacy
- claim outcome certainty
- replace clinician decision-making
- attempt full personalized psychiatry
- model every variable in mental health treatment

---

## 15. Validation-Ready Design Features
This logic architecture is useful because it can be tested case by case.

We can validate:
- whether rankings are plausible
- whether avoid flags make sense
- whether explanations match clinician reasoning
- whether confidence drops appropriately when data is weak

That makes this engine prototype-friendly and evidence-friendly.

---

## 16. Immediate Next Build Steps
This logic map should now be converted into:

1. candidate medication universe for MVP scope
2. structured data schema
3. rule tables for each logic layer
4. explanation generation templates
5. sample patient cases
6. manual engine walkthroughs on those cases

That is how we turn the logic map into a functioning prototype core.

---

## 17. Final Summary
The recommendation engine should behave like a conservative, explainable prescribing support layer.

Its job is to:
- remove poor-fit options
- elevate better-fit options
- explain the ranking clearly
- communicate caution honestly
- remain useful under real clinical constraints

This is the actual core of the product.
