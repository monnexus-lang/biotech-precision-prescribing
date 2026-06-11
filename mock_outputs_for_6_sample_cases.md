# Mock Outputs for 6 Sample Cases

## Purpose
These are **mock recommendation outputs** generated from the current MVP logic, data schema, output schema, sample patient cases, and expected behavior table.

These are not production recommendations and not final clinical advice.
They are prototype outputs designed to test:
- readability
- logic consistency
- confidence calibration
- explanation quality
- usefulness in a clinician-facing workflow

---

# CASE_001 — First-Line Start With Useful PGx Data

## Output Metadata
- **Output ID:** OUT_CASE_001
- **Recommendation Status:** Full recommendation
- **Confidence Level:** Moderate support

## Primary Recommendation
**Escitalopram**

**Why it rose to the top:**
- better current metabolism fit relative to some peers
- clean first-line profile in this case
- no prior intolerance or non-response history
- no active medication burden complicating selection

## Secondary Recommendations
**Sertraline**
- reasonable first-line alternative
- acceptable overall fit
- slightly less favored due to current side-effect priority/context tradeoff

**Mirtazapine**
- may help with sleep disturbance
- not ranked first because sedation is not clearly desirable as a dominant feature in this case

## Avoid / Caution
**Paroxetine — Caution**
- deprioritized due to side-effect burden concerns relative to cleaner alternatives

**Fluoxetine — Caution**
- lower-ranked because sleep disturbance and activation-style concerns make it a less attractive first choice here

## Dose Guidance
**Standard-start supported**

**Dose note:**
No strong current signal requiring a lower-start recommendation, but usual clinical caution remains appropriate.

## Key Driver Summary
- better metabolism fit
- clean first-line scenario
- no prior poor-fit history
- sleep/anxiety context considered without forcing a heavily sedating option

## Confidence Summary
**Moderate support**

**Why not higher:**
This is a first-line case with no prior antidepressant history, so one major personalization signal is missing even though PGx is available.

## Data Limitations
- no prior antidepressant response history
- side-effect priority information is directionally useful but not deeply developed

---

# CASE_002 — Switch Due to Side Effects With Prior Intolerance Signal

## Output Metadata
- **Output ID:** OUT_CASE_002
- **Recommendation Status:** Full recommendation
- **Confidence Level:** Moderate support

## Primary Recommendation
**Escitalopram**

**Why it rose to the top:**
- avoids repeating a known poorly tolerated prior option
- cleaner fit in the current situation than the prior medication
- usable alternative in a switch-for-side-effects scenario
- no major current medication burden preventing consideration

## Secondary Recommendations
**Mirtazapine**
- considered because sleep disturbance is present
- not ranked first because sedation sensitivity makes it a mixed-fit option rather than a clean winner

**Bupropion**
- considered because it may avoid some serotonergic side-effect burdens
- not ranked first because anxiety/sleep context makes it a more cautious alternative

## Avoid / Caution
**Sertraline — Avoid**
- previously partially effective but poorly tolerated
- GI upset and insomnia are treated as meaningful negative fit signals

**Fluoxetine — Caution**
- lower-ranked due to sleep/activation-style concerns in this context

**Paroxetine — Caution**
- lower-ranked due to sedation and side-effect burden concerns relative to cleaner alternatives

## Dose Guidance
**Consider lower start**

**Dose note:**
Because this is a sensitivity-heavy switch case with prior side-effect burden, a more conservative starting approach is reasonable.

## Key Driver Summary
- prior intolerance to sertraline strongly shaped ranking
- recommendation prioritizes moving away from a known poor-fit option
- PGx context supports differentiation but does not override tolerance history
- sedation and sleep factors influenced ordering of alternatives

## Confidence Summary
**Moderate support**

**Why:**
The case has useful PGx and clear prior treatment history, but the tradeoffs between sleep disturbance, sedation sensitivity, and side-effect priorities keep this from being a high-certainty case.

## Data Limitations
- limited depth of multi-drug treatment history
- no broader longitudinal response pattern beyond one key prior medication

---

# CASE_003 — Switch Due to Non-Response With Cleaner Tolerance History

## Output Metadata
- **Output ID:** OUT_CASE_003
- **Recommendation Status:** Full recommendation
- **Confidence Level:** Moderate to higher support

## Primary Recommendation
**Venlafaxine**

**Why it rose to the top:**
- provides a differentiated option after same-agent non-response
- prior history suggests lack of efficacy rather than intolerance
- no major current interaction burden preventing consideration
- offers a cleaner “move forward” logic than retrying the same ineffective medication

## Secondary Recommendations
**Duloxetine**
- reasonable differentiated alternative
- acceptable switch option where prior SSRI response was poor

**Bupropion**
- considered because sexual side-effect concern is present
- not ranked first because the main driver is non-response recovery rather than preference optimization alone

## Avoid / Caution
**Escitalopram — Caution**
- downgraded due to clear prior non-response
- not treated as unsafe, but not a top-fit repeat choice

**Paroxetine — Caution**
- deprioritized due to side-effect burden concerns relative to stronger alternatives

## Dose Guidance
**Standard-start supported**

**Dose note:**
No dominant current signal requiring special dose caution beyond routine clinical judgment.

## Key Driver Summary
- prior non-response was the main negative signal
- prior tolerance prevented crude blanket avoidance logic
- differentiated alternatives were favored over repeating the same ineffective option
- sexual side-effect priorities helped rank secondary options

## Confidence Summary
**Moderate to higher support**

**Why:**
This case has usable PGx, a clear prior treatment signal, and a relatively clean medication environment. Confidence is not maximal because response prediction remains inherently limited.

## Data Limitations
- history limited to a small number of prior antidepressant trials
- no richer symptom trajectory data included

---

# CASE_004 — Interaction-Heavy / Polypharmacy Case

## Output Metadata
- **Output ID:** OUT_CASE_004
- **Recommendation Status:** Limited-support recommendation
- **Confidence Level:** Limited to moderate support

## Primary Recommendation
**Sertraline**

**Why it rose to the top:**
- relatively cleaner fit than several alternatives in a polypharmacy-heavy environment
- no strong reason to elevate more caution-heavy candidates above it
- current case favors simpler, lower-burden options

## Secondary Recommendations
**Escitalopram**
- reasonable alternative
- not ranked first because the overall interaction/sensitivity environment remains cautious and differentiation is limited

**Mirtazapine — lower-ranked consider**
- sleep disturbance creates some fit logic
- not favored because sedation sensitivity and high falls risk are meaningful concerns

## Avoid / Caution
**Paroxetine — Strong caution**
- side-effect and sensitivity burden make it unattractive in this context

**Fluoxetine — Caution**
- interaction and activation-style tradeoffs reduce attractiveness in a complex medication environment

**Mirtazapine — Caution**
- sedation/falls risk limits suitability despite sleep-fit benefits

## Dose Guidance
**Caution on standard start**

**Dose note:**
Polypharmacy, partial PGx, and sensitivity/falls context justify a more cautious starting approach.

## Key Driver Summary
- medication environment was a major ranking driver
- safer/cleaner interaction fit was prioritized over theoretical elegance
- sedation and falls concerns materially influenced ranking
- partial PGx reduced confidence and prevented overprecision

## Confidence Summary
**Limited to moderate support**

**Why:**
This case has meaningful polypharmacy, partial PGx, and several competing caution signals. The engine can still help, but the recommendation should be treated as carefully qualified.

## Data Limitations
- PGx profile incomplete
- interaction-heavy context reduces clean separation between candidates
- falls/sensitivity risk narrows the comfortable recommendation space

---

# CASE_005 — Incomplete Data / Limited-Support Case

## Output Metadata
- **Output ID:** OUT_CASE_005
- **Recommendation Status:** Insufficient data
- **Confidence Level:** Limited support

## Primary Recommendation
**No robust primary recommendation generated**

## Secondary Recommendations
No ranked alternatives provided with strong support.

## Avoid / Caution
**Global caution on interpretation**
- current medication list incomplete
- prior antidepressant history unclear
- current antidepressant not confirmed
- no PGx data available

## Dose Guidance
**Insufficient support for dose guidance**

**Dose note:**
Dose-related guidance is not reliable in this case because key medication and PGx inputs are missing.

## Key Driver Summary
- recommendation strength is limited by missing core decision inputs
- engine appropriately avoids pretending certainty where the case is weakly specified

## Confidence Summary
**Limited support**

**Why:**
Critical inputs are missing, including medication history, medication confirmation, and PGx profile.

## Data Limitations
- current medication list uncertain
- current antidepressant identity uncertain
- prior response history incomplete
- no PGx profile
- no reliable organ function or preference data

## Recommended Next Data Needed
- confirmed current antidepressant name
- structured prior antidepressant history
- confirmed current medication list
- PGx data if available
- key comorbidity and sensitivity flags

---

# CASE_006 — Older Adult / Sensitivity-Heavy Case

## Output Metadata
- **Output ID:** OUT_CASE_006
- **Recommendation Status:** Full recommendation
- **Confidence Level:** Moderate support

## Primary Recommendation
**Escitalopram**

**Why it rose to the top:**
- cleaner safety/tolerance balance than more sedating or burden-heavy alternatives in an older adult case
- avoids overcommitting to options that worsen falls/sedation concerns
- reasonably compatible with a conservative starting approach

## Secondary Recommendations
**Sertraline**
- reasonable alternative with acceptable overall fit
- not clearly superior to the top option in this caution-heavy context

**Duloxetine — cautious consider**
- differentiated alternative
- not ranked first because sensitivity and age-related caution favor cleaner/tighter options first

## Avoid / Caution
**Mirtazapine — Strong caution**
- downgraded because falls risk and sedation sensitivity outweigh sleep-fit benefit

**Paroxetine — Strong caution**
- deprioritized due to side-effect burden and older-adult sensitivity concerns

**Bupropion — Caution**
- lowered because sleep disturbance makes activation-style tradeoff less attractive

## Dose Guidance
**Consider lower start**

**Dose note:**
Age, intermediate metabolism signals, mild kidney impairment, and falls/sensitivity context support a conservative starting approach.

## Key Driver Summary
- age-related sensitivity strongly influenced ranking
- falls risk and sedation sensitivity downgraded some otherwise plausible options
- PGx contributed to caution but did not dominate the full decision
- safer cleaner-fit options were prioritized over context-mismatched choices

## Confidence Summary
**Moderate support**

**Why:**
The case has usable PGx and clear safety-context information, but sensitivity-heavy older adult prescribing appropriately limits certainty.

## Data Limitations
- no prior antidepressant history available
- some ranking differentiation depends on safety-context weighting rather than history-based fit

---

## Final Note
These mock outputs are meant to test whether the current engine feels:
- conservative
- clinically readable
- trustable in tone
- honest about uncertainty
- aligned with NHS-aware workflow and decision support principles

