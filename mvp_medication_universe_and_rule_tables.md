# MVP Medication Universe and Rule Tables

## 1. Purpose
This document defines the initial antidepressant medication universe for the MVP and the first-pass rule tables that drive recommendation behavior.

Its purpose is to answer:
- which medications are in scope for the MVP?
- how should the engine reason about them?
- what upgrades, downgrades, cautions, and confidence effects should apply?
- how do we keep the first engine narrow, explainable, and clinically believable?

This is not a final clinical reference standard.
It is the first operating rulebook for the MVP recommendation engine.

---

## 2. Scope Principle
The MVP should start with a **limited medication universe**.

Why:
- easier to reason about
- easier to validate
- easier to explain
- easier to test across sample cases
- lower risk of fake complexity

The goal is not to include every antidepressant immediately.
The goal is to include a clinically meaningful starter set that covers common prescribing decisions and exposes the engine to real ranking tradeoffs.

---

## 3. Recommended MVP Medication Universe
### Core MVP set
The first medication universe should include a focused set of commonly used antidepressant options with meaningful differences in tolerance, interaction profile, and PGx relevance.

### Proposed in-scope medications
**SSRIs**
- sertraline
- escitalopram
- fluoxetine
- paroxetine

**SNRIs**
- venlafaxine
- duloxetine

**Other common options**
- mirtazapine
- bupropion

### Why this set works
This set gives the MVP:
- common first-line and switching options
- meaningful metabolism and tolerance differentiation
- enough diversity to test ranking logic
- enough breadth for realistic sample-case output
- a manageable rule surface

### Out of scope for MVP v1
For now, exclude:
- tricyclic antidepressants
- MAOIs
- less commonly used specialist options
- augmentation strategies
- combination antidepressant regimens
- non-antidepressant psychiatric medications as recommendation targets

### Why excluded
These add major complexity, safety burden, and workflow ambiguity too early.

---

## 4. Medication Universe by Class
| Medication | Class | Why Included in MVP |
|---|---|---|
| Sertraline | SSRI | Common, useful benchmark option, good for first-line and switching logic |
| Escitalopram | SSRI | Common, clean comparator, useful first-line and switching candidate |
| Fluoxetine | SSRI | Common, mechanistically relevant, useful for differentiation |
| Paroxetine | SSRI | Useful as a caution-heavy comparator and ranking stress test |
| Venlafaxine | SNRI | Important switch option and ranking differentiator |
| Duloxetine | SNRI | Important alternative option with different fit patterns |
| Mirtazapine | Other | Strongly useful for sleep/appetite/tolerance differentiation |
| Bupropion | Other | Useful differentiator for activation/sexual side-effect/weight logic where appropriate |

---

## 5. Rule Design Principles
### Principle 1 — Red flags dominate
Strong safety, prior intolerance, or interaction concerns should outweigh weak positives.

### Principle 2 — Prior patient history matters a lot
Observed poor tolerance or clear non-response should materially affect ranking.

### Principle 3 — PGx is important, not absolute
Metabolism fit should influence ranking and dose caution, but should not override obvious clinical or safety concerns.

### Principle 4 — Clean interaction profile is valuable
In constrained/NHS-like workflow, simpler safer fit matters.

### Principle 5 — Mirtazapine/bupropion-style differentiation is useful
The engine should use clinical context and side-effect priorities to separate otherwise similar candidates.

### Principle 6 — The MVP must stay conservative
Where rules are weak or conflicting, the output should qualify confidence rather than force certainty.

---

## 6. Universal Rule Categories
Each medication in scope should be evaluated against the same universal rule categories:

1. prior intolerance rules
2. prior non-response rules
3. PGx/metabolism rules
4. interaction burden rules
5. age/sensitivity rules
6. sedation/falls rules
7. sexual side-effect / weight-gain preference rules
8. sleep-related fit rules
9. confidence impact rules

This keeps the engine consistent across drugs.

---

## 7. Universal Hard-Downgrade Rules
These rules apply across the medication universe unless later refined.

| Rule Category | Trigger | Output Effect |
|---|---|---|
| Prior intolerance | Same medication previously poorly tolerated | Strong downgrade or avoid |
| Severe side-effect stop | Same medication stopped due to significant side effects | Strong downgrade or avoid |
| Major interaction concern | Current medication environment creates major concern | Strong caution or avoid |
| Strong metabolism mismatch | PGx signal strongly conflicts with medication fit | Downgrade; may trigger caution/avoid depending on severity |
| High-risk sensitivity context | Safety-sensitive context with poor-fit medication pattern | Downgrade or strong caution |

### Notes
These rules create the engine’s “red weight” logic.
They should not be easily overridden by soft positives.

---

## 8. Universal Moderate-Downgrade Rules
| Rule Category | Trigger | Output Effect |
|---|---|---|
| Prior non-response | Same medication previously ineffective | Downgrade from top rank |
| Partial response with poor overall fit | Mixed prior history and current competing concerns | Moderate downgrade |
| Partial PGx with weak differentiation | Important metabolism uncertainty | Confidence reduction; possibly moderate downgrade |
| Polypharmacy burden | Medication adds complexity in current context | Moderate downgrade or caution |
| Sedation mismatch | Medication profile conflicts with avoid-sedation priority or falls risk | Moderate downgrade |

---

## 9. Universal Upgrade Rules
| Rule Category | Trigger | Output Effect |
|---|---|---|
| Prior tolerance support | Similar or same medication previously well tolerated and no major failure signal | Mild-to-moderate upgrade |
| Cleaner interaction fit | Lower current medication burden vs alternatives | Mild-to-moderate upgrade |
| Better PGx/metabolism fit | Candidate aligns better with available PGx signal | Mild-to-moderate upgrade |
| Sleep-fit support | Medication profile fits sleep-disturbance context and no strong safety mismatch | Mild upgrade |
| Side-effect priority fit | Candidate better matches patient priorities than peers | Mild upgrade |

### Design note
These upgrades should help differentiate candidates, but not overpower strong safety negatives.

---

## 10. Medication-Specific Rule Table — Sertraline
### General role in MVP
Baseline common SSRI; useful first-line and switch comparator.

### Positive fit patterns
- reasonable first-line candidate in cleaner cases
- acceptable when interaction burden is not high
- can remain a solid comparator in broad cases

### Downgrade patterns
- prior poor tolerance to sertraline
- prior clear non-response to sertraline
- PGx pattern suggesting weaker fit where relevant
- GI side-effect sensitivity if that is a dominant concern
- insomnia/agitation history if prior use suggested that problem

### Explanation labels commonly associated
- cleaner first-line fit
- prior intolerance
- prior non-response
- metabolism concern
- side-effect concern

---

## 11. Medication-Specific Rule Table — Escitalopram
### General role in MVP
Clean common SSRI comparator; useful first-line and switching candidate.

### Positive fit patterns
- common first-line candidate in cleaner cases
- may rank well when interaction burden is manageable
- may compare favorably against less clean alternatives in simple contexts

### Downgrade patterns
- prior poor tolerance to escitalopram
- prior clear non-response
- PGx-related mismatch where relevant
- QT-related caution if that flag is included and meaningful
- interaction or sensitivity issues in specific contexts

### Explanation labels commonly associated
- reasonable first-line fit
- prior response failure
- prior intolerance
- metabolism mismatch
- caution in current context

---

## 12. Medication-Specific Rule Table — Fluoxetine
### General role in MVP
Useful SSRI alternative with distinctive fit/tradeoff profile.

### Positive fit patterns
- reasonable alternative when patient priorities fit its profile better than peers
- useful switching candidate when some other SSRIs are downgraded

### Downgrade patterns
- prior poor tolerance or clear non-response
- interaction-heavy cases where a cleaner option is preferable
- activation/insomnia sensitivity if those concerns are prominent
- PGx or interaction factors that complicate fit

### Explanation labels commonly associated
- alternative SSRI option
- activation/sleep caution
- interaction burden concern
- prior poor fit

---

## 13. Medication-Specific Rule Table — Paroxetine
### General role in MVP
Important comparator because it helps the engine show caution logic clearly.

### Positive fit patterns
- should rarely be a casual first-line winner in a conservative MVP unless context strongly favors it

### Downgrade patterns
- sedation sensitivity
- weight-gain concern
- sexual side-effect concern
- older adult / falls risk context
- interaction burden / caution-heavy environment
- prior intolerance or poor fit

### Explanation labels commonly associated
- side-effect burden concern
- sedation concern
- weight concern
- sexual side-effect concern
- older adult caution

### Strategic note
Paroxetine is useful in MVP mainly because it forces the engine to prove it can de-prioritize appropriately.

---

## 14. Medication-Specific Rule Table — Venlafaxine
### General role in MVP
Important SNRI switch candidate and differentiator.

### Positive fit patterns
- may rise when prior SSRI failure exists and no major competing caution appears
- useful as a differentiated alternative in non-response scenarios

### Downgrade patterns
- prior poor tolerance
- interaction-heavy context if burden increases materially
- sensitivity-heavy older adult case if cleaner options exist
- dose sensitivity or caution-heavy cases where a gentler option is preferable

### Explanation labels commonly associated
- alternative after SSRI failure
- caution in sensitivity-heavy context
- interaction burden
- prior poor tolerance

---

## 15. Medication-Specific Rule Table — Duloxetine
### General role in MVP
Useful alternative SNRI with different fit tradeoffs from venlafaxine.

### Positive fit patterns
- reasonable switching candidate when history and interaction profile support it
- useful alternative if prior SSRI fit is poor and current context is manageable

### Downgrade patterns
- prior intolerance or non-response
- interaction or organ-function-related caution where relevant
- sensitivity-heavy context if cleaner options exist

### Explanation labels commonly associated
- switch candidate with differentiated fit
- caution due to current context
- prior poor fit

---

## 16. Medication-Specific Rule Table — Mirtazapine
### General role in MVP
Important differentiator for sleep-related fit and tolerance tradeoffs.

### Positive fit patterns
- sleep disturbance present
- patient would benefit from a non-activating direction
- prior intolerance to more activating/GI-problematic options if context supports this logic

### Downgrade patterns
- strong avoid-sedation priority
- high falls risk
- older adult sensitivity-heavy case
- weight-gain concern when used as a preference signal

### Explanation labels commonly associated
- sleep-fit support
- sedation concern
- falls risk concern
- weight-gain concern

### Strategic note
Mirtazapine is valuable because it makes the engine visibly context-sensitive rather than “SSRI-only.”

---

## 17. Medication-Specific Rule Table — Bupropion
### General role in MVP
Important differentiator where activation, sexual side-effect, or weight concerns matter.

### Positive fit patterns
- avoid sexual side effects priority
- avoid weight gain priority
- history suggests cleaner fit than serotonergic alternatives in that dimension

### Downgrade patterns
- seizure-risk caution
- sleep disturbance / insomnia sensitivity
- anxiety/activation sensitivity if strong in current context
- prior poor tolerance

### Explanation labels commonly associated
- lower sexual side-effect burden fit
- lower weight-gain concern fit
- activation concern
- seizure-risk caution
- sleep caution

### Strategic note
Bupropion helps the MVP show that side-effect priorities and clinical context actually influence recommendations.

---

## 18. PGx / Metabolism Rule Table
This first-pass table stays at a principle level and avoids pretending exact final pharmacogenomic dosing rules are already locked.

| PGx Pattern | Expected Engine Behavior |
|---|---|
| Better metabolism fit relative to peers | Mild-to-moderate upgrade |
| Strong mismatch with candidate | Moderate downgrade or strong caution |
| Partial PGx data only | Confidence reduction; avoid overprecision |
| No PGx data | Engine can still run using non-genetic logic, but confidence drops |
| PGx suggests sensitivity/exposure concern | Consider lower-start or caution-on-standard-start guidance |

### Rule discipline
PGx should shape ranking and dose caution, but should not erase obvious prior intolerance or interaction burden.

---

## 19. Prior History Rule Table
| Prior History Pattern | Output Effect |
|---|---|
| Same medication well tolerated and partly helpful | Mild upgrade |
| Same medication no response | Moderate downgrade |
| Same medication poorly tolerated | Strong downgrade / avoid |
| Similar pattern of poor tolerance in relevant context | Moderate downgrade |
| No treatment history | Confidence remains lower than fully informed case |

### Important distinction
The engine must distinguish:
- **ineffective**
from
- **intolerable**

These are not the same signal.

---

## 20. Interaction Rule Table
| Interaction Context | Output Effect |
|---|---|
| Cleaner medication fit than peers | Upgrade |
| Moderate interaction burden | Caution / moderate downgrade |
| Major interaction concern | Strong caution / avoid |
| Polypharmacy with multiple competing factors | Confidence reduction + favor simpler option |

### Design rule
In interaction-heavy NHS-style real-world cases, cleaner fit should often beat theoretically elegant but operationally messier choices.

---

## 21. Age / Sensitivity / Falls Rule Table
| Context | Output Effect |
|---|---|
| Older adult with falls risk | Downgrade more sedating / sensitivity-heavy options |
| Sedation sensitivity | Downgrade sedating options |
| Mild organ function caution | Trigger conservative dose note where relevant |
| Multiple sensitivity flags | Favor cleaner/lower-burden candidate; reduce confidence if tradeoffs are strong |

---

## 22. Sleep / Side-Effect Priority Rule Table
| Patient Priority / Context | Output Effect |
|---|---|
| Sleep disturbance present | Mild upgrade for sleep-fit option if no major safety mismatch |
| Avoid sedation priority | Downgrade sedating options |
| Avoid sexual side effects priority | Upgrade relatively better-fit option; downgrade heavier-burden peers |
| Avoid weight gain priority | Upgrade relatively better-fit option; downgrade heavier-burden peers |
| GI sensitivity concern | Downgrade candidates with prior GI intolerance pattern or less suitable fit |

### Design note
These are differentiators, not masters.
They should help break ties, not overpower red-flag safety logic.

---

## 23. Confidence Rule Table
| Situation | Expected Confidence Effect |
|---|---|
| Complete PGx + usable treatment history + low conflict | Higher support possible |
| Strong PGx but no treatment history | Moderate support |
| Good history but no PGx | Moderate or limited support depending on case |
| Partial PGx + polypharmacy + conflicting signals | Moderate or limited support |
| Highly incomplete data | Limited support / insufficient-data mode |

### Confidence rule
Confidence is not about how much the engine “likes” the top option.
It is about how defensible and complete the case-level evidence is.

---

## 24. Rule Priority Hierarchy
When rules conflict, use this priority order:

1. major safety concern
2. major interaction concern
3. prior intolerance
4. strong metabolism mismatch
5. older adult / sensitivity-heavy caution
6. prior non-response
7. cleaner interaction fit
8. side-effect priority fit
9. sleep-fit / preference differentiators

### Why this matters
This stops the engine from recommending a superficially attractive option that is wrong in practice.

---

## 25. Dose Guidance Rule Table
The MVP should use coarse dose-thinking categories rather than pretending exact dose precision.

| Condition | Output Style |
|---|---|
| No major sensitivity signal | Standard-start supported |
| Metabolism sensitivity concern | Consider lower start |
| Older adult / falls / sensitivity-heavy case | Caution on standard start |
| Incomplete data | Insufficient support for dose guidance |

### Rule discipline
Only generate dose guidance when supported by actual logic.
Otherwise stay conservative.

---

## 26. Explanation Template Library
### Positive explanation labels
- better metabolism fit
- cleaner interaction profile
- no prior intolerance history
- stronger fit after prior treatment failure elsewhere
- sleep-fit support
- lower side-effect burden relative to peers

### Negative explanation labels
- prior intolerance
- prior non-response
- interaction concern
- metabolism mismatch
- sedation/falls concern
- activation/sleep concern
- side-effect burden concern
- limited supporting data

### Confidence explanation labels
- history incomplete
- PGx unavailable
- partial PGx only
- conflicting signals present
- ranking separation limited

---

## 27. Immediate Use of These Rule Tables
This document should now be used to:

1. generate mock outputs for the 6 sample cases
2. create internal candidate scoring sheets
3. create manual walkthrough notes
4. identify where medication-specific rules feel too weak or too broad

This is the first point where the engine can begin behaving like a real product.

---

## 28. Known Gaps / Future Refinement Areas
This first-pass rulebook still needs future refinement in:
- tighter medication-specific PGx logic
- more precise interaction tables
- better handling of special clinical contexts
- clearer boundaries around preferences vs safety signals
- future expansion to broader medication scope

That is expected.
The MVP does not need final perfection.
It needs believable, conservative, testable behavior.

---

## 29. Final Summary
The MVP medication universe should stay narrow and strategically chosen.

The first-pass rule tables should help the engine do four things well:
- remove poor-fit options
- elevate cleaner-fit options
- explain why clearly
- stay honest about uncertainty

That is enough to begin real prototype behavior testing.

