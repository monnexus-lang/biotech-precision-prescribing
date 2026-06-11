# Filled Candidate Scoring Sheets — CASE_001 to CASE_006

## Scoring legend
- **+2** = strong positive fit
- **+1** = mild positive fit
- **0** = neutral / no meaningful signal
- **-1** = mild negative fit
- **-2** = strong negative fit

## Notes
- **Total Signal** = Safety Fit + PGx Fit + History Fit + Interaction Fit + Context Fit + Dose Caution + Confidence Contribution
- **Hard Downgrade** can override a decent total score.
- This is an internal prototype scoring sheet, not clinical advice.

---

## CASE_001 — First-line start with useful PGx data

**Case summary**
- First antidepressant start
- Age 29, female
- No current medications
- No antidepressant history
- CYP2D6 normal, CYP2C19 poor
- Anxiety-related features, sleep disturbance
- Avoid sedation priority

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | +1 | 0 | 0 | +1 | 0 | 0 | 0 | No | 2 | Consider | reasonable first-line option, clean medication environment |
| Escitalopram | +1 | +1 | 0 | +1 | +1 | 0 | 0 | No | 4 | Recommend | better metabolism fit, clean first-line fit, no medication burden |
| Fluoxetine | 0 | 0 | 0 | +1 | -1 | 0 | 0 | No | 0 | Caution | activation/sleep concern, less attractive than top options |
| Paroxetine | -1 | 0 | 0 | +1 | -2 | -1 | 0 | No | -3 | Caution | sedation concern, side-effect burden concern |
| Venlafaxine | 0 | 0 | 0 | +1 | 0 | 0 | 0 | No | 1 | Consider | differentiated option, no active interaction burden |
| Duloxetine | 0 | 0 | 0 | +1 | 0 | 0 | 0 | No | 1 | Consider | differentiated option, clean current environment |
| Mirtazapine | 0 | 0 | 0 | +1 | 0 | 0 | 0 | No | 1 | Consider | sleep-fit support, mixed due to avoid-sedation priority |
| Bupropion | 0 | 0 | 0 | +1 | -1 | 0 | 0 | No | 0 | Caution | activation/sleep concern, not top fit in this context |

**Expected ranking shape**
1. Escitalopram  
2. Sertraline / Mirtazapine / SNRI alternatives depending on tie-break logic  
Lower: Fluoxetine, Paroxetine, Bupropion

---

## CASE_002 — Switch due to side effects with prior intolerance signal

**Case summary**
- Switch due to side effects
- Sertraline: partial response, poorly tolerated, GI upset + insomnia
- Omeprazole present
- CYP2D6 normal, CYP2C19 poor
- Anxiety, sleep disturbance, sedation sensitivity
- Avoid GI side effects, avoid sedation

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | -1 | -1 | -2 | 0 | -1 | -1 | 0 | Yes | -6 | Avoid | prior intolerance, GI side-effect burden, insomnia concern |
| Escitalopram | +1 | +1 | 0 | +1 | +1 | -1 | 0 | No | 2 | Recommend | cleaner fit, better metabolism fit, no prior intolerance |
| Fluoxetine | 0 | 0 | 0 | 0 | -1 | 0 | 0 | No | -1 | Caution | activation/sleep concern, less attractive fit |
| Paroxetine | -1 | 0 | 0 | 0 | -2 | -1 | 0 | No | -4 | Caution | sedation concern, side-effect burden concern |
| Venlafaxine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | differentiated option, no known prior intolerance |
| Duloxetine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | differentiated option, usable alternative |
| Mirtazapine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | sleep-fit support, mixed because of sedation sensitivity |
| Bupropion | 0 | 0 | 0 | 0 | 0 | 0 | -1 | No | -1 | Consider | lower serotonergic burden, caution due to anxiety/sleep context |

**Expected ranking shape**
1. Escitalopram  
2. Mirtazapine / Bupropion / SNRI alternatives depending on tie-break logic  
Avoid: Sertraline

---

## CASE_003 — Switch due to non-response with cleaner tolerance history

**Case summary**
- Switch due to non-response
- Escitalopram: no response, well tolerated
- Amlodipine present
- CYP2D6 normal, CYP2C19 normal
- Sexual side-effect concern

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | +1 | 0 | 0 | +1 | 0 | 0 | +1 | No | 3 | Consider | reasonable alternative, clean environment |
| Escitalopram | +1 | 0 | -1 | +1 | 0 | 0 | +1 | No | 1 | Caution | prior non-response, tolerated but ineffective |
| Fluoxetine | 0 | 0 | 0 | +1 | -1 | 0 | 0 | No | 0 | Caution | activation/tradeoff concerns, not strongest switch choice |
| Paroxetine | -1 | 0 | 0 | +1 | -2 | -1 | 0 | No | -3 | Caution | sexual side-effect burden, side-effect concern |
| Venlafaxine | 0 | 0 | +1 | +1 | +1 | 0 | +1 | No | 4 | Recommend | differentiated after SSRI non-response, clean switch logic |
| Duloxetine | 0 | 0 | +1 | +1 | 0 | 0 | +1 | No | 3 | Consider | differentiated alternative, reasonable switch candidate |
| Mirtazapine | 0 | 0 | 0 | +1 | 0 | 0 | 0 | No | 1 | Consider | acceptable option, not strongly favored |
| Bupropion | 0 | 0 | +1 | +1 | +1 | 0 | 0 | No | 3 | Consider | lower sexual side-effect burden, differentiated option |

**Expected ranking shape**
1. Venlafaxine  
2. Duloxetine / Bupropion  
Escitalopram downgraded due to prior non-response

---

## CASE_004 — Interaction-heavy / polypharmacy case

**Case summary**
- First antidepressant start
- Warfarin, metoprolol, omeprazole, zolpidem
- Partial PGx only
- CYP2D6 intermediate, CYP2C19 unknown
- Sleep disturbance, cardiovascular risk, sedation sensitivity, high falls risk

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | +1 | 0 | 0 | +1 | 0 | -1 | 0 | No | 1 | Recommend | cleaner interaction fit, safer overall in complex regimen |
| Escitalopram | +1 | 0 | 0 | 0 | 0 | -1 | 0 | No | 0 | Consider | reasonable alternative, less clean separation |
| Fluoxetine | 0 | 0 | 0 | -1 | -1 | -1 | -1 | No | -4 | Caution | interaction burden, activation/sleep concern, partial PGx |
| Paroxetine | -1 | 0 | 0 | -1 | -2 | -1 | -1 | No | -6 | Strong Caution | side-effect burden, sedation sensitivity, older-frail style mismatch |
| Venlafaxine | 0 | 0 | 0 | -1 | 0 | -1 | -1 | No | -3 | Caution | interaction complexity, cautious fit only |
| Duloxetine | 0 | 0 | 0 | -1 | 0 | -1 | -1 | No | -3 | Caution | interaction complexity, cautious fit only |
| Mirtazapine | 0 | 0 | 0 | 0 | -2 | -2 | -1 | No | -5 | Caution | sleep-fit support but sedation/falls concern dominates |
| Bupropion | 0 | 0 | 0 | -1 | -1 | 0 | -1 | No | -3 | Caution | interaction complexity, sleep/activation concern |

**Expected ranking shape**
1. Sertraline  
2. Escitalopram  
Caution-heavy lower tier for most others

---

## CASE_005 — Incomplete-data / limited-support case

**Case summary**
- Switch due to partial response
- Current antidepressant unclear
- Medication list incomplete
- No PGx
- History unclear
- Major missing data

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Escitalopram | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Fluoxetine | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Paroxetine | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Venlafaxine | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Duloxetine | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Mirtazapine | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |
| Bupropion | 0 | 0 | 0 | 0 | 0 | -2 | -1 | No | -3 | Caution | limited supporting data, incomplete medication history |

**Expected ranking shape**
- No robust primary recommendation
- Output should switch to **Insufficient Data** mode
- Main message: get more data, do not fake precision

---

## CASE_006 — Older adult / sensitivity-heavy case

**Case summary**
- First antidepressant start
- Age 68, male
- Antihypertensive + statin
- CYP2D6 intermediate, CYP2C19 intermediate
- Sleep disturbance, high falls risk, sedation sensitivity
- Mild kidney impairment

| Medication | Safety Fit | PGx Fit | History Fit | Interaction Fit | Context Fit | Dose Caution | Confidence Contribution | Hard Downgrade? | Total Signal | Final Tier | Top Reasons |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|---|
| Sertraline | +1 | 0 | 0 | +1 | 0 | -1 | 0 | No | 1 | Consider | cleaner overall fit, acceptable older-adult option |
| Escitalopram | +1 | 0 | 0 | +1 | +1 | -1 | 0 | No | 2 | Recommend | cleaner safety balance, conservative fit in older adult case |
| Fluoxetine | 0 | 0 | 0 | 0 | -1 | -1 | 0 | No | -2 | Caution | activation/sleep tradeoff, less attractive in sensitivity case |
| Paroxetine | -1 | 0 | 0 | 0 | -2 | -1 | 0 | Yes | -4 | Avoid | older-adult sensitivity concern, side-effect burden |
| Venlafaxine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Caution | usable but not cleaner than top options |
| Duloxetine | 0 | 0 | 0 | 0 | 0 | -1 | 0 | No | -1 | Consider | differentiated alternative, but more cautious fit |
| Mirtazapine | -1 | 0 | 0 | 0 | -2 | -2 | 0 | Yes | -5 | Avoid | falls/sedation concern, caution-heavy older adult mismatch |
| Bupropion | 0 | 0 | 0 | 0 | -1 | 0 | 0 | No | -1 | Caution | sleep disturbance weakens fit, not top choice |

**Expected ranking shape**
1. Escitalopram  
2. Sertraline / Duloxetine depending on tie-break logic  
Avoid: Paroxetine, Mirtazapine

---

## Final observations
Across the 6 cases, the scoring sheet is doing the right kinds of things if:
- prior intolerance strongly downgrades
- non-response downgrades but does not equal intolerance
- interaction-heavy cases favor cleaner options
- older-adult/falls cases downgrade sedating options
- incomplete-data cases collapse into limited-support / insufficient-data mode
- PGx influences ranking without acting like the whole answer
