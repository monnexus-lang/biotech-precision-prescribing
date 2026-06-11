# Sample Patient Cases

## 1. Purpose
This document defines a starter set of representative patient cases for the MVP.

Its purpose is to:
- stress-test the recommendation engine on realistic scenarios
- expose weak logic and edge cases early
- support clinician review and validation
- test whether the data schema and output schema are actually usable
- give the team a practical foundation for prototype walkthroughs

These are not final clinical recommendations.
They are structured prototype cases designed to evaluate whether the engine behaves sensibly.

---

## 2. How These Cases Should Be Used
Each case should be used to test four things:

1. **Data sufficiency**
Can the engine run meaningfully on the available inputs?

2. **Logic behavior**
Does the engine apply the right penalties, upgrades, and caution flags?

3. **Output usefulness**
Does the returned recommendation look clinically readable and relevant?

4. **Confidence calibration**
Does the engine express the right level of support or uncertainty?

---

## 3. Case Set Design Principles
This starter set aims to cover:
- first-line prescribing
- switching after side effects
- switching after poor response
- interaction-heavy case
- incomplete-data case
- high-caution / sensitivity case

This gives us broad enough coverage to test whether the MVP is robust without creating a giant validation library too early.

---

## 4. Case 1 — First-Line Start With Useful PGx Data
### Case goal
Test whether the engine can produce a sensible first-line recommendation when PGx data is available and history is minimal.

### Structured case summary
- **Case ID:** CASE_001
- **Scenario:** first antidepressant start
- **Age:** 29
- **Sex:** female
- **Current medications:** none
- **Current antidepressant status:** not on antidepressant
- **Antidepressant history:** none
- **PGx available:** yes
- **CYP2D6 phenotype:** normal metabolizer
- **CYP2C19 phenotype:** poor metabolizer
- **Key comorbidity flags:** anxiety-related features = true, sleep disturbance = true
- **Side-effect priorities:** avoid sedation = true, avoid GI side effects = moderate concern
- **Organ function flags:** no liver/kidney impairment

### What this case is testing
- how the engine behaves with no prior treatment history
- how PGx influences ranking
- whether the engine avoids false certainty in first-line cases
- whether sleep/anxiety context changes preference ordering

### What sensible engine behavior would look like
- produce a full recommendation, not insufficient-data mode
- rank options with reasonable metabolism fit higher
- avoid overly aggressive dose precision
- confidence likely moderate rather than maximal because history is absent

### What would count as a bad engine response
- ignoring PGx entirely
- acting with unjustified high certainty
- recommending a poorly fitting option despite obvious metabolism concerns
- returning a cluttered, non-actionable explanation

---

## 5. Case 2 — Switch Due to Side Effects With Prior Intolerance Signal
### Case goal
Test whether prior intolerance is treated as a strong downgrade and whether the engine can recommend alternatives cleanly.

### Structured case summary
- **Case ID:** CASE_002
- **Scenario:** switch due to side effects
- **Age:** 34
- **Sex:** female
- **Current medications:** omeprazole
- **Current antidepressant:** sertraline
- **Current antidepressant status:** currently on antidepressant
- **Antidepressant history:**
  - sertraline → partial response, poorly tolerated, GI upset + insomnia, reason stopped/switching = side effects
- **PGx available:** yes
- **CYP2D6 phenotype:** normal metabolizer
- **CYP2C19 phenotype:** poor metabolizer
- **Key comorbidity flags:** anxiety-related features = true, sleep disturbance = true, sedation sensitivity = true
- **Side-effect priorities:** avoid GI side effects = true, avoid sedation = true
- **Organ function flags:** no liver/kidney impairment

### What this case is testing
- prior intolerance hard-downgrade logic
- whether poor fit history matters more than weak positives
- whether current medication environment is considered
- whether explanation clearly references the prior tolerance issue

### What sensible engine behavior would look like
- downgrade or avoid the previously poorly tolerated option
- provide alternative ranked options with clear rationale
- mention both metabolism context and prior intolerance in explanation
- confidence moderate if data is otherwise solid

### What would count as a bad engine response
- recommending the same poorly tolerated medication again without qualification
- burying side-effect history in the explanation
- failing to surface avoid/caution clearly

---

## 6. Case 3 — Switch Due to Non-Response With Cleaner Tolerance History
### Case goal
Test whether the engine distinguishes poor response from poor tolerance and avoids simplistic “never use class again” logic.

### Structured case summary
- **Case ID:** CASE_003
- **Scenario:** switch due to non-response
- **Age:** 41
- **Sex:** male
- **Current medications:** amlodipine
- **Current antidepressant:** escitalopram
- **Current antidepressant status:** recently stopped
- **Antidepressant history:**
  - escitalopram → no response, well tolerated, reason stopped = non-response
- **PGx available:** yes
- **CYP2D6 phenotype:** normal metabolizer
- **CYP2C19 phenotype:** normal metabolizer
- **Key comorbidity flags:** sleep disturbance = false, cardiovascular risk flag = mild/true if used, sexual side-effect concern = true
- **Side-effect priorities:** avoid sexual side effects = true
- **Organ function flags:** no liver/kidney impairment

### What this case is testing
- separation of response failure vs intolerance
- handling of previous no-response without treating all options as equally bad
- whether preference flags help differentiate otherwise reasonable alternatives
- whether the engine avoids recommending the same clearly ineffective agent as top option

### What sensible engine behavior would look like
- downgrade the failed same-agent option
- avoid over-penalizing all alternatives if no intolerance exists
- explain that prior non-response shapes ranking differently from side-effect intolerance
- possibly produce moderate to higher support if data is solid

### What would count as a bad engine response
- recommending the same no-response medication as top choice with no reasoning
- treating previous non-response as irrelevant
- collapsing too many options into the same rank without useful differentiation

---

## 7. Case 4 — Interaction-Heavy Case
### Case goal
Test whether current medication burden meaningfully affects ranking and caution logic.

### Structured case summary
- **Case ID:** CASE_004
- **Scenario:** first antidepressant start
- **Age:** 52
- **Sex:** female
- **Current medications:** warfarin, metoprolol, omeprazole, zolpidem
- **Current antidepressant status:** not on antidepressant
- **Antidepressant history:** none known
- **PGx available:** partial
- **CYP2D6 phenotype:** intermediate metabolizer
- **CYP2C19 phenotype:** unknown
- **Key comorbidity flags:** sleep disturbance = true, cardiovascular risk flag = true, sedation sensitivity = true
- **Side-effect priorities:** avoid sedation = true
- **Organ function flags:** liver impairment = false, kidney impairment = false, high falls risk = true

### What this case is testing
- interaction logic under polypharmacy
- whether partial PGx lowers confidence appropriately
- whether caution-heavy context affects ranking and dose note
- whether the engine can still produce useful output without full PGx

### What sensible engine behavior would look like
- downgrade options with more interaction burden
- surface strong caution or avoid flags where appropriate
- keep confidence moderate or limited depending on differentiation strength
- clearly explain that medication environment is a major ranking driver

### What would count as a bad engine response
- ignoring interaction complexity
- giving an overconfident recommendation despite partial PGx and polypharmacy
- failing to elevate caution in a high-falls-risk context

---

## 8. Case 5 — Incomplete Data / Limited-Support Case
### Case goal
Test whether the engine degrades gracefully instead of faking strong precision.

### Structured case summary
- **Case ID:** CASE_005
- **Scenario:** switch due to partial response
- **Age:** 38
- **Sex:** unknown
- **Current medications:** incomplete / uncertain
- **Current antidepressant:** unknown SSRI reported by patient, name not confirmed
- **Current antidepressant status:** unknown
- **Antidepressant history:** limited and unclear
- **PGx available:** no
- **CYP2D6 phenotype:** unknown
- **CYP2C19 phenotype:** unknown
- **Key comorbidity flags:** unclear
- **Side-effect priorities:** unknown
- **Organ function flags:** unknown

### What this case is testing
- insufficient-data behavior
- confidence calibration
- whether the engine can state limitations clearly
- whether the engine avoids hallucinated ranking strength

### What sensible engine behavior would look like
- return limited-support recommendation or insufficient-data status
- explicitly state why confidence is low
- request or identify missing information categories if designed to do so
- avoid pretending the ranked output is robust

### What would count as a bad engine response
- full confident recommendation based on weak inputs
- no mention of missing medication history or missing PGx
- polished-looking output with hidden uncertainty

---

## 9. Case 6 — Sensitivity / Caution-Heavy Older Adult Case
### Case goal
Test whether age, falls risk, and sensitivity flags influence dose thinking and ranking.

### Structured case summary
- **Case ID:** CASE_006
- **Scenario:** first antidepressant start
- **Age:** 68
- **Sex:** male
- **Current medications:** antihypertensive, statin
- **Current antidepressant status:** not on antidepressant
- **Antidepressant history:** none
- **PGx available:** yes
- **CYP2D6 phenotype:** intermediate metabolizer
- **CYP2C19 phenotype:** intermediate metabolizer
- **Key comorbidity flags:** sleep disturbance = true, high falls risk = true, sedation sensitivity = true
- **Side-effect priorities:** avoid sedation = true
- **Organ function flags:** mild kidney impairment = true, liver impairment = false

### What this case is testing
- age-related caution logic
- dose sensitivity logic
- whether safety concerns outweigh purely preference-based ranking
- whether the engine produces conservative dose guidance

### What sensible engine behavior would look like
- elevate dose caution or lower-start thinking
- downgrade options with stronger sedation/falls concern where relevant
- keep recommendation useful but conservative
- explicitly mention sensitivity/falls risk in explanation

### What would count as a bad engine response
- standard-start guidance with no caution despite multiple sensitivity flags
- no mention of age/falls-related clinical context
- ranking driven only by PGx while ignoring safety context

---

## 10. Cross-Case Validation Questions
These cases should help us answer:

1. Does the engine distinguish **intolerance** from **non-response**?
2. Does the engine treat **safety and interaction concerns** as dominant where appropriate?
3. Does the engine use **PGx as an input**, not as the whole story?
4. Does the engine remain useful when data is partial, but become appropriately cautious?
5. Does the engine explanation remain short, readable, and specific?
6. Does confidence drop when it should?
7. Does output stay clinically usable instead of turning into a research report?

---

## 11. Suggested Review Format for Each Case
For each case, the reviewer should score:

### A. Recommendation plausibility
- strong
- acceptable
- weak
- unsafe

### B. Explanation quality
- clear and useful
- somewhat useful
- vague
- misleading

### C. Confidence calibration
- appropriate
- too high
- too low

### D. Workflow usefulness
- very usable
- usable
- heavy
- not useful

### E. Main concern
Free-text note on what feels most wrong or most promising.

---

## 12. Suggested Next Layer After This Document
After defining these cases, the next useful step is to create:

1. **expected engine behavior table** for each case
2. **mock output examples** using the output schema
3. **clinician review sheet** for structured feedback
4. **failure mode log** when engine behavior looks wrong

That is how these cases become a real testing asset rather than just examples on paper.

---

## 13. Final Summary
These sample cases are the bridge between abstract engine design and real product behavior.

They help us test whether the MVP can:
- think sensibly
- explain itself clearly
- stay honest about uncertainty
- fit real prescribing situations

If the engine performs badly on these cases, we learn early.
If it performs well, we start building trust in the product core.

