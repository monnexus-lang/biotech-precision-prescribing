# Candidate Scoring Sheet

## 1. Purpose
For each patient case, every candidate medication gets scored the same way so ranking becomes:
- consistent
- explainable
- easier to debug
- less vibes-based

This is **semi-structured scoring**, not fake precision.

## 2. Scoring dimensions
Use this scale for each dimension:
- **+2** = strong positive fit
- **+1** = mild positive fit
- **0** = neutral / no meaningful signal
- **-1** = mild negative fit
- **-2** = strong negative fit

Some dimensions can also trigger a **hard downgrade** regardless of total score.

## 3. Core scoring fields
For each medication, score:

### A. Safety fit
Questions:
- Is there a strong safety concern here?
- Does this option clash with age/falls/sensitivity context?
- Is this clearly riskier than peers?

Score:
- +2 very safe/clean in this case
- 0 no strong signal
- -2 strong safety concern

### B. PGx / metabolism fit
Questions:
- Does PGx support this candidate?
- Is there metabolism mismatch?
- Is dose sensitivity concern present?

Score:
- +2 strong relative fit
- 0 unknown/no useful PGx signal
- -2 strong mismatch

### C. Prior history fit
Questions:
- Was this drug or similar drug tolerated?
- Was there non-response?
- Was there intolerance?
- Is current scenario switch due to side effects or efficacy failure?

Score:
- +2 prior good/tolerated signal
- -1 prior non-response
- -2 prior intolerance / poor fit

### D. Interaction fit
Questions:
- Does the current medication list make this candidate cleaner or messier?
- Is there moderate or major interaction burden?

Score:
- +2 clearly cleaner than peers
- 0 no major issue
- -2 major interaction concern

### E. Clinical context fit
Questions:
- Does this fit sleep issues, sedation sensitivity, sexual side-effect concern, weight concern, anxiety/activation concerns, seizure risk, etc.?
- Does the broader patient context support or weaken fit?

Score:
- +2 strong context match
- 0 neutral
- -2 strong context mismatch

### F. Dose caution
This is not a main ranking score in the same way. It is a modifier.

Use:
- **0** = no special caution
- **-1** = lower-start consideration
- **-2** = strong caution on standard start

### G. Confidence contribution
This is also not a direct efficacy score. It reflects how well-supported this candidate judgment is.

Use:
- **+1** = strong support from data
- **0** = moderate/normal support
- **-1** = limited support because data is weak/conflicted

# 4. Hard downgrade triggers
If any of these are present, mark **Hard Downgrade = Yes**:
- prior poor tolerance to same medication
- major interaction concern
- strong metabolism mismatch
- major older-adult/falls/sedation mismatch
- seizure-risk conflict where relevant
- other clear no-go pattern

If hard downgrade = yes, the candidate usually cannot be **Recommend**, even if total score is decent.

# 5. Final tier rules
After scoring, assign:

### Recommend
Usually:
- total score strong
- no hard downgrade
- no major safety issue
- acceptable confidence

### Consider
Usually:
- decent but mixed score
- some caution or weaker fit
- still clinically usable

### Caution
Usually:
- meaningful drawback present
- not ideal, but not absolute avoid
- or confidence too weak for stronger placement

### Avoid
Usually:
- hard downgrade
- or multiple strong negatives
- or clearly worse than peers

# 6. Output reasons field
For each candidate, add:

### Positive reasons
Pick 2–4 max:
- better metabolism fit
- cleaner interaction profile
- no prior intolerance
- prior tolerance support
- sleep-fit support
- lower side-effect burden
- differentiated after prior non-response

### Negative reasons
Pick 2–4 max:
- prior intolerance
- prior non-response
- interaction concern
- metabolism mismatch
- sedation/falls concern
- activation/sleep concern
- sexual side-effect burden
- weight-gain concern
- limited supporting data

# 7. Sheet template
Use this exact table per case:

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|

# 8. Total signal calculation
A simple working formula:

**Total Signal = Safety + PGx + History + Interaction + Context + Dose Caution + Confidence Contribution**

This is not “truth,” just structured comparison.

Important:
- **Safety fit** and **hard downgrades** should override pretty totals
- a candidate with a nice score but a hard downgrade is still not a top recommendation

# 9. Example filled sheet for CASE_002
Case reminder:
- switch due to side effects
- sertraline partial response but poorly tolerated
- GI upset + insomnia
- CYP2D6 normal
- CYP2C19 poor
- anxiety + sleep disturbance + sedation sensitivity
- avoid GI side effects
- avoid sedation

## Example scoring table

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | -1 | -1 | -2 | 0 | -1 | -1 | 0 | Yes | -6 | Avoid | prior intolerance, GI side-effect burden, insomnia concern |
| Escitalopram | +1 | +1 | 0 | +1 | +1 | -1 | 0 | No | +2 | Recommend | cleaner fit, better metabolism fit, no prior intolerance |
| Fluoxetine | 0 | 0 | 0 | 0 | -1 | 0 | 0 | No | -1 | Caution | activation/sleep concern, less attractive fit |
| Paroxetine | -1 | 0 | 0 | 0 | -2 | -1 | 0 | No | -4 | Caution | sedation concern, side-effect burden concern |
| Venlafaxine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | differentiated option, no known prior intolerance |
| Duloxetine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | differentiated option, usable alternative |
| Mirtazapine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | sleep-fit support, mixed because of sedation sensitivity |
| Bupropion | 0 | 0 | 0 | 0 | 0 | 0 | -1 | No | -1 | Consider | lower serotonergic burden, caution due to anxiety/sleep context |

# 10. How to read this correctly
This is not saying:
“Escitalopram scored +2 therefore it is scientifically perfect.”

It’s saying:
- compared to peers in this case,
- after penalties and upgrades,
- it is the cleanest current option.

That’s exactly what we need.

# 11. What this fixes
This scoring sheet solves 5 problems:

### 1. Stops vague ranking
Now we know why drug A beat drug B.

### 2. Makes engine behavior repeatable
Different cases can be compared more consistently.

### 3. Makes debugging easier
If ranking looks wrong, we can inspect the bad dimension.

### 4. Prevents PGx over-dominance
PGx becomes one scored layer, not the whole answer.

### 5. Helps prototype implementation
This is close to actual engine mechanics now.

# 12. Recommended use rules
Use these rules when filling it:
- do not give +2 or -2 casually
- use 0 often when signal is weak
- use hard downgrade sparingly but seriously
- keep top reasons short
- if two candidates tie, let explanation/context decide order
- if data is weak, reduce confidence contribution

# 13. What next after this
Now we should do this in order:
1. finalize this scoring framework
2. score **all 8 medications across all 6 cases**
3. compare results with our current mock outputs
4. fix mismatches
5. then lock prototype logic

The highest-value next step is:
**fill this scoring sheet for CASE_001 to CASE_006**.
