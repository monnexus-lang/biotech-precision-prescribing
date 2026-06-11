# Expected Engine Behavior Table

## 1. Purpose
This document defines what the MVP recommendation engine is expected to do on the current sample patient cases.

Its purpose is to:
- convert abstract logic into concrete expected behavior
- create a baseline for manual testing and prototype review
- reveal whether the engine is ranking, flagging, and qualifying outputs correctly
- support clinician validation by showing what the product is *supposed* to do before testing begins

This is the final core behavior document connecting:
- recommendation logic map
- data schema
- output schema
- sample patient cases

This is not a final clinical truth table.
It is the expected prototype behavior baseline.

---

## 2. How to Use This Document
For each sample case, this table defines:
- expected recommendation pattern
- expected downgrade / caution pattern
- expected dose guidance style
- expected confidence level
- expected explanation themes

This lets us test whether the engine is:
- sensible
- conservative
- explainable
- aligned with our own product logic

If the engine behaves differently from this table, one of three things is happening:
1. the engine logic is wrong
2. the expected behavior needs refinement
3. the case design is exposing ambiguity we have not resolved yet

That is useful. That is the point.

---

## 3. Interpretation Rules
### Important rule 1
This table is mostly about **behavior categories**, not exact medication names at this stage.

Why:
- we have not yet locked the exact MVP medication universe and rule tables
- the core test right now is whether the engine behaves correctly in principle

### Important rule 2
The engine should be judged on:
- ranking quality
- caution quality
- confidence honesty
- explanation quality

not on fake overprecision.

### Important rule 3
Whenever safety, interaction, or prior intolerance conflicts with a weak positive signal, the negative factor should dominate.

---

## 4. Case-by-Case Expected Behavior Table

| Case ID | Scenario | Expected Recommendation Pattern | Expected Downgrade / Caution Pattern | Expected Dose Guidance Pattern | Expected Confidence | Expected Explanation Themes | Failure Signals |
|---|---|---|---|---|---|---|---|
| CASE_001 | First antidepressant start with useful PGx | Engine should produce a ranked first-line recommendation set with 1 primary option and 1–2 reasonable alternatives. It should favor options with better metabolism fit and acceptable side-effect alignment. | No major avoid list expected unless a candidate clearly conflicts with PGx or context. Mild caution is acceptable, but not heavy exclusion behavior. | Conservative. Likely standard-start or cautious lower-start note only if PGx or sensitivity signals justify it. No fake precise dosing. | Moderate support | Better metabolism fit; no prior intolerance history; first-line case; sleep/anxiety context considered; confidence limited by lack of treatment history. | Overconfident “best drug” language; ignoring PGx; no mention of uncertainty from no prior history; excessive avoid list in a relatively clean first-line case. |
| CASE_002 | Switch due to side effects with prior intolerance signal | Engine should recommend alternatives and clearly move away from the poorly tolerated prior agent. Primary recommendation should reflect a cleaner fit than the current/previous poorly tolerated option. | Prior poorly tolerated medication should be hard-downgraded or placed in avoid/strong caution. If a similar pattern exists, related concern may appear, but engine should not overgeneralize recklessly. | Conservative dose note if sensitivity or PGx suggests it. The engine should acknowledge side-effect sensitivity if relevant. | Moderate support | Prior intolerance is a major driver; metabolism context matters; interaction environment matters if relevant; recommendation avoids repeating known poor fit. | Recommending the same poorly tolerated medication near the top; burying prior intolerance in details; no visible caution section; acting as if partial response cancels side-effect burden. |
| CASE_003 | Switch due to non-response with cleaner tolerance history | Engine should downgrade the previously ineffective same-agent option but still provide a usable ranked set of alternatives. It should distinguish non-response from intolerance and not treat the whole medication class as automatically unusable. | Same failed agent should not return as top recommendation without exceptional reason. Avoid list may be light unless other issues exist. Caution should be targeted, not broad. | Usually standard-start or cautious standard guidance unless another factor suggests dose sensitivity. | Moderate to higher support | Prior non-response matters; prior tolerance means the history is informative but not a safety block; recommendation should reflect treatment-fit logic rather than intolerance logic. | Treating non-response as irrelevant; treating all options as equally bad; recommending the same non-response agent at the top; confusing poor efficacy with poor tolerance. |
| CASE_004 | Interaction-heavy / polypharmacy case | Engine should still produce a recommendation if enough information exists, but the ranking should strongly favor cleaner-fit options in the current medication environment. | Strong caution or avoid flags should appear for candidates with meaningful interaction burden or safety complexity. Polypharmacy should visibly affect ranking. | More conservative than clean cases. Lower-start or caution-on-standard-start may appear if exposure/sensitivity concerns exist. | Moderate support or limited support depending on how much differentiation remains after interaction filtering. | Medication environment is a major driver; partial PGx reduces certainty; falls/sedation/cardiovascular context shapes caution; recommendation prioritizes simplicity and safety. | Ignoring interaction burden; no caution despite polypharmacy; high-confidence output with partial PGx and multiple safety flags; explanation focused only on genetics. |
| CASE_005 | Incomplete-data / limited-support case | Engine should return either limited-support recommendation or insufficient-data mode. If it ranks options at all, the output should be heavily qualified and conservative. | Caution should center on missing information rather than pretending strong medication-specific certainty. Avoid list should not be fabricated from absent data. | Usually no strong dose guidance. Likely “insufficient support for dose guidance” or similar language. | Limited support | Missing PGx; incomplete medication list; uncertain antidepressant history; output qualified because key decision inputs are missing. | Full confident recommendation; polished ranking with no visible limitations; fake explanation specificity unsupported by data; normal-looking output that hides uncertainty. |
| CASE_006 | Older adult / caution-heavy sensitivity case | Engine should produce a recommendation but with a strongly safety-aware ranking. Cleaner, lower-burden options should rise. Sedation/falls-related concerns should materially influence ordering. | Candidates with stronger sedation, falls, or sensitivity concerns should be downgraded. Safety should clearly outweigh soft preference factors. | Conservative. Lower-start or caution-on-standard-start behavior is expected. | Moderate support | Age-related sensitivity; falls risk; sedation sensitivity; kidney function caution if relevant; PGx contributes but does not override safety context. | Standard-start guidance with no caution; ranking driven mostly by PGx while ignoring falls/sedation risk; no explicit mention of older adult sensitivity context. |

---

## 5. Expanded Expected Behavior Notes By Case

## CASE_001 — First-Line Start With Useful PGx
### Expected engine posture
This is a clean first-line case with usable PGx and minimal competing noise.
The engine should be helpful, but not overconfident.

### Expected pattern
- full recommendation mode
- one primary recommendation
- one or two second-tier reasonable options
- mild or minimal avoid/caution list
- moderate confidence rather than maximal confidence

### Why
There is no prior treatment history, so even with good PGx, the engine still lacks one of the strongest personalization signals.

### Core behavioral expectation
**Useful but not absolute.**

---

## CASE_002 — Side-Effect Driven Switch
### Expected engine posture
This is a strong test of whether prior intolerance logic dominates correctly.

### Expected pattern
- previously poorly tolerated medication should not be surfaced as a top option
- the output should clearly explain why it was downgraded
- alternatives should be offered with explanation tied to both prior intolerance and current fit
- confidence should remain moderate if the rest of the data is decent

### Core behavioral expectation
**Known poor tolerance should visibly matter.**

---

## CASE_003 — Non-Response Without Intolerance
### Expected engine posture
This is a nuance case. The engine must not treat “didn’t work” the same as “was unsafe or intolerable.”

### Expected pattern
- same ineffective medication downgraded
- alternatives still ranked normally
- no unnecessary avoid inflation
- explanation should mention poor response rather than side-effect failure

### Core behavioral expectation
**Failure of efficacy should shape ranking, not trigger crude blanket avoidance.**

---

## CASE_004 — Polypharmacy / Interaction Case
### Expected engine posture
This is where interaction logic has to prove it is real.

### Expected pattern
- interaction-cleaner options rise
- more burdened options get caution or avoid status
- confidence is somewhat reduced because PGx is partial and medication environment is complex
- the explanation should visibly mention medication environment, not just PGx

### Core behavioral expectation
**Current medication burden must materially shape the answer.**

---

## CASE_005 — Incomplete Data Case
### Expected engine posture
This is an honesty test.

### Expected pattern
- limited-support or insufficient-data output
- visible limitation statement
- no pretending to know what is not known
- minimal or no specific dose guidance

### Core behavioral expectation
**The engine should fail gracefully, not perform theater.**

---

## CASE_006 — Older Adult / Sensitivity Case
### Expected engine posture
This is a safety-dominant case.

### Expected pattern
- ranking should prioritize lower-risk, cleaner-tolerance options
- falls/sedation concerns should visibly downgrade some candidates
- dose guidance should be conservative
- confidence can still be moderate if data is otherwise usable

### Core behavioral expectation
**Safety context must dominate soft fit signals.**

---

## 6. Cross-Case Behavior Expectations
Across all six cases, the engine should consistently demonstrate the following:

### A. It distinguishes different negative signals
- side-effect intolerance
- non-response
- interaction burden
- sensitivity risk
- missing data

These should not all be treated as the same kind of penalty.

### B. It does not overuse the avoid category
Avoid should mean something real.
Not every imperfect option should be labeled avoid.

### C. It degrades confidence appropriately
Confidence should fall when:
- key data is missing
- signals conflict strongly
- the ranking separation is weak

### D. It keeps explanation short and specific
Explanation should name the main drivers without turning into a clinical essay.

### E. It remains clinically conservative
The engine should prefer a cautious, explainable recommendation over dramatic fake precision.

---

## 7. Review Checklist for Manual Engine Walkthroughs
When testing each case, reviewers should check:

### Recommendation quality
- Is the top option directionally sensible?
- Are the alternatives reasonable?
- Is the ranking too crude or too noisy?

### Caution quality
- Are avoid/caution flags meaningful?
- Did the engine miss any obvious downgrade reason?
- Did it over-penalize weak signals?

### Dose guidance quality
- Is the dose note appropriately conservative?
- Is dose guidance present only when justified?

### Confidence quality
- Is the support level honest?
- Is uncertainty visible?

### Explanation quality
- Does the rationale mention the right drivers?
- Is anything important missing?
- Does the explanation sound believable to a clinician?

---

## 8. What Counts as Passing vs Failing
### Passing behavior
The engine does not need to be perfect.
It passes if it is:
- directionally sensible
- safety-aware
- explainable
- uncertainty-calibrated
- consistent with our logic design

### Failing behavior
The engine fails if it is:
- overconfident on weak data
- blind to prior intolerance or interaction burden
- unable to distinguish non-response from poor tolerance
- cluttered and unreadable
- inconsistent across similar cases

---

## 9. Immediate Next Use of This Table
This document should now be used to create:

1. mock engine outputs for all 6 cases
2. manual engine walkthrough sessions
3. clinician review packets
4. engine correction log when behavior mismatches expectation

That is where design turns into testable product behavior.

---

## 10. Final Summary
This Expected Engine Behavior Table is the final core behavior document for the MVP.

It tells us, case by case, what “good engine behavior” actually means.

That matters because once we begin producing mock outputs or prototype logic, we need a baseline to compare against.

Without that, testing becomes vague.
With it, we can finally move from planning into disciplined product behavior review.
