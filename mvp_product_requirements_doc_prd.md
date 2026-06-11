# MVP Product Requirements Doc (PRD)

## 1. Document Purpose
This PRD translates the MVP concept into a buildable product specification.

Its job is to answer:
- what exactly are we building?
- who is it for?
- what should the user see and do?
- what data is required?
- what recommendation logic blocks are needed?
- what must the prototype prove?

This is not the final enterprise software specification.
This is the **founder-grade build spec** for the first real product prototype.

---

## 2. Product Name (Working)
**Working name:** Precision Prescribing Co-Pilot

This is a temporary product name for internal use.

---

## 3. Product Summary
A clinician-facing decision support tool that helps guide antidepressant selection and starting-dose decisions using pharmacogenomic and core clinical data.

The system should provide:
- ranked medication recommendations
- options to avoid or use cautiously
- starting-dose guidance where relevant
- concise clinical rationale
- confidence expression
- interaction and safety flags

The product is designed for fast interpretation in an NHS-aware clinical context.

---

## 4. Primary Objective
Help a clinician make a better antidepressant prescribing decision for a specific patient at the point of treatment initiation or early treatment change.

---

## 5. Product Scope
### In scope for MVP
- antidepressant selection support
- starting-dose guidance support
- pharmacogenomic interpretation relevant to antidepressant prescribing
- medication interaction checks relevant to recommendation quality
- prior treatment history incorporation
- clinician-facing recommendation summary

### Out of scope for MVP
- depression diagnosis
- psychotherapy recommendations
- broad mental health management
- management of all psychiatric medications
- autonomous prescribing
- direct EHR integration in first prototype
- patient-facing app experience
- full longitudinal monitoring system

---

## 6. Target User
### Primary user
Prescribing clinician involved in antidepressant choice.

Potential early users:
- psychiatrist
- GP
- specialist mental health prescriber
- clinical pharmacist

### User constraints
- limited time
- varying familiarity with pharmacogenomics
- low tolerance for complexity
- high need for trust and explainability
- final accountability for prescribing decision remains with them

---

## 7. Core Use Case
A clinician is selecting an antidepressant for a patient who is:
- starting treatment, or
- switching after poor response, side effects, or partial response

The clinician wants help answering:
- what is the best-fit option for this patient?
- what should I avoid or deprioritize?
- do I need to change the starting dose?
- are there metabolism or interaction issues that matter here?

---

## 8. User Story Set
### User Story 1
As a clinician, I want to enter a patient’s relevant genetic and clinical information so I can get a better-informed antidepressant recommendation.

### User Story 2
As a clinician, I want the system to rank medication options clearly so I can act quickly.

### User Story 3
As a clinician, I want to understand *why* an option is recommended or flagged so I can trust the output.

### User Story 4
As a clinician, I want the product to flag caution and interaction issues so I avoid unsafe or poor-fit options.

### User Story 5
As a clinician, I want the recommendation to be fast and easy to read so it fits my workflow.

---

## 9. MVP Functional Requirements
### FR1. Patient Case Input
The system must allow a clinician to enter or review a patient case using structured fields.

### FR2. Pharmacogenomic Input Handling
The system must accept relevant pharmacogenomic marker inputs and map them into usable prescribing logic.

### FR3. Medication History Capture
The system must capture prior antidepressant exposure and response/tolerance history.

### FR4. Medication Interaction Review
The system must account for current medications and identify material interactions affecting recommendation quality.

### FR5. Recommendation Ranking
The system must generate a ranked list of antidepressant options.

### FR6. Avoid/Caution Logic
The system must flag medications that should be avoided or used cautiously based on available information.

### FR7. Dose Guidance
The system must provide starting-dose guidance when the available evidence or logic supports it.

### FR8. Explanation Layer
The system must provide concise rationale for each major recommendation or warning.

### FR9. Confidence Expression
The system must communicate an appropriate confidence level or recommendation strength.

### FR10. Clinician-Facing Summary View
The system must produce a readable summary suitable for rapid clinical review.

### FR11. Case Save/Export for Pilot Use
The prototype should support saving or exporting a recommendation summary for review in pilot settings.

---

## 10. Non-Functional Requirements
### NFR1. Fast interpretation
The core recommendation view should be understandable in under 30 seconds.

### NFR2. Low cognitive load
The interface should minimize clutter and avoid excessive genomics detail unless expanded.

### NFR3. Explainability
The system must not behave like a pure black box.

### NFR4. Conservative tone
Language should support clinical decision-making without overclaiming certainty.

### NFR5. Workflow realism
The prototype should be usable without requiring impossible data collection burden.

### NFR6. Auditability
Recommendations should be traceable back to logic blocks or evidence categories at a high level.

### NFR7. NHS-aware usability
The interface and workflow should assume time pressure, simplicity needs, and cautious adoption behavior.

---

## 11. Input Data Requirements
### Required data fields
**Patient context**
- age
- sex where relevant
- key comorbidities

**Current treatment context**
- current medications
- current antidepressant status
- reason for new prescription or switch

**Treatment history**
- previous antidepressants tried
- response outcome for each where known
- side effects / intolerance where known
- partial response / non-response if known

**Pharmacogenomic profile**
- relevant metabolism markers / phenotypes
- relevant gene-based flags included in MVP scope

### Optional but useful data fields
- weight
- kidney/liver impairment flags
- symptom severity baseline
- specific side-effect sensitivities
- adherence concerns

### Product rule
Required fields must stay limited enough that a clinician can complete a case quickly.

---

## 12. Output Requirements
The recommendation summary must include the following blocks.

### OR1. Top recommendation block
- primary recommended antidepressant option
- short rationale
- starting-dose note if applicable

### OR2. Secondary options block
- next-best alternatives
- short rationale for each

### OR3. Avoid / caution block
- options to avoid or use carefully
- reason category for each warning

### OR4. Risk flags block
- medication interaction flags
- metabolism concerns
- relevant safety concerns

### OR5. Confidence block
- recommendation strength / confidence level
- brief explanation of confidence basis where useful

### OR6. Case summary block
- short recap of the patient factors driving the recommendation

---

## 13. Recommendation Logic Architecture
The MVP recommendation engine should use a structured hybrid logic approach.

### Logic Layer 1 — Rule-based safety and exclusion
Used for:
- contraindication-style logic
- key interaction-based disqualification or caution
- strong metabolism-related flags
- basic safety boundaries

### Logic Layer 2 — Pharmacogenomic interpretation
Used for:
- metabolism phenotype implications
- likely dose sensitivity or caution needs
- fit/misfit signals based on included markers

### Logic Layer 3 — Clinical context matching
Used for:
- prior intolerance history
- non-response history
- current medication environment
- selected comorbidity effects on recommendation quality

### Logic Layer 4 — Ranking layer
Used for:
- ordering the best-fit options
- creating the final ranked recommendation list
- generating confidence expression based on evidence completeness and logic agreement

### Strategic note
The early prototype should prioritize logic that is:
- explainable
- clinically plausible
- easy to review
- safe to pilot

---

## 14. Screens / Interface Structure
### Screen 1 — Case Intake Screen
Purpose: capture patient data for the recommendation engine.

#### Sections
- patient basics
- relevant comorbidities
- current medication list
- antidepressant treatment history
- pharmacogenomic profile input
- reason for current prescribing decision

#### UX requirements
- structured form fields
- dropdowns/checklists where possible
- minimal free text dependence
- clear required vs optional fields

---

### Screen 2 — Recommendation Summary Screen
Purpose: show the clinician the main output.

#### Sections
- primary recommendation
- secondary options
- avoid/caution options
- dose guidance
- rationale summary
- risk flags
- confidence level

#### UX requirements
- recommendation visible above the fold
- no long scrolling for key answer
- clear visual separation of recommend / caution / avoid
- concise language first, expandable details second

---

### Screen 3 — Expanded Reasoning / Evidence View
Purpose: allow deeper inspection for trust and pilot evaluation.

#### Sections
- key patient factors considered
- genetics summary
- medication history summary
- interaction summary
- rationale behind ranking
- evidence / rule category explanation at a high level

#### UX requirements
- optional expansion, not mandatory for routine use
- readable and non-academic language
- useful for clinician review and pilot feedback

---

### Screen 4 — Export / Share Summary
Purpose: generate a concise case summary for pilot documentation or discussion.

#### Possible outputs
- printable recommendation summary
- PDF or text export
- structured recommendation note

---

## 15. Case Intake Field Design
### Section A — Patient Basics
- age
- sex
- relevant weight field if needed

### Section B — Comorbidities
- anxiety-related conditions if relevant
- cardiovascular issues if relevant
- liver impairment
- kidney impairment
- seizure-related risk if relevant
- other selected comorbid flags within scope

### Section C — Current Medications
- active medications list
- checkbox or interaction-aware selection structure

### Section D — Antidepressant History
- previously used medication(s)
- response status: good / partial / none / unknown
- intolerance status
- side effects encountered
- reason stopped

### Section E — Pharmacogenomics
- metabolism phenotype inputs
- selected marker interpretation inputs
- manual entry or predefined phenotype selection in MVP

### Section F — Current Decision Context
- starting first antidepressant
- switching due to side effects
- switching due to non-response
- switching due to partial response
- other limited controlled options

---

## 16. Recommendation View Layout
### Header area
- patient case label / ID
- recommendation timestamp

### Primary answer card
- best-fit antidepressant
- suggested dose guidance
- confidence level
- top-line rationale

### Secondary options card
- ranked alternatives
- short reasons for consideration

### Caution / avoid card
- flagged medications
- reason labels such as interaction, prior intolerance, metabolism concern, safety concern

### Driver factors card
- main factors influencing recommendation

### Expandable detail section
- deeper review for pilot users, advisors, and validation work

---

## 17. Confidence Model Requirements
The system must not present false certainty.

### Confidence should depend on:
- completeness of input data
- strength / consistency of logic signals
- presence of conflicting factors
- strength of recommendation justification

### Confidence display should be conservative
Examples:
- High support
- Moderate support
- Limited support

Avoid over-precise numerical certainty in the first prototype unless clearly justified.

---

## 18. Safety / Guardrail Requirements
### Guardrail 1
The product must clearly state that it is decision support and not a replacement for clinical judgment.

### Guardrail 2
Recommendations with major missing data should be clearly qualified.

### Guardrail 3
The system should avoid making strong suggestions when confidence is weak.

### Guardrail 4
High-risk interactions or caution factors should be visibly elevated.

### Guardrail 5
The tool should avoid implying guaranteed efficacy.

---

## 19. Pilot Readiness Requirements
The prototype should support early pilot learning.

### It should allow us to test:
- whether clinicians understand the output
- whether they trust the rationale
- whether it affects their thinking
- whether data entry burden is acceptable
- whether the structure fits real prescribing workflow

### Pilot artifacts needed
- saved recommendation summaries
- structured feedback form compatibility
- clinician review notes field if useful

---

## 20. Success Metrics for the Prototype
### Product usability metrics
- average time to complete case input
- average time to interpret recommendation
- clinician usefulness rating
- clinician trust rating
- recommendation clarity rating

### Product behavior metrics
- proportion of cases generating usable recommendation output
- proportion of outputs with qualified vs stronger confidence
- frequency of avoid/caution flags

### Strategic validation metrics
- recommendation acceptance or influence rate
- pilot clinician willingness to reuse tool
- perceived workflow fit

---

## 21. Risks and Failure Modes
### Risk 1 — Overcomplicated intake
If the form is too heavy, clinicians will disengage.

### Risk 2 — Weak recommendation clarity
If the answer is too vague, the product loses value.

### Risk 3 — Black-box feel
If users cannot understand the rationale, trust collapses.

### Risk 4 — Too much genomics, not enough clinical practicality
If the output feels like a lab report instead of a prescribing tool, adoption fails.

### Risk 5 — Overclaiming
If the prototype sounds more certain than the evidence supports, credibility is damaged.

---

## 22. Build Priorities
### Priority 1
Recommendation summary screen

### Priority 2
Case intake screen with minimal required fields

### Priority 3
Recommendation logic scaffolding with explainable rationale

### Priority 4
Avoid/caution safety logic

### Priority 5
Exportable recommendation summary for pilot use

### Priority 6
Expanded reasoning view

---

## 23. Prototype Definition
The first prototype should be a lightweight clinician-facing web tool that:
- accepts structured patient data
- processes pharmacogenomic and clinical context
- outputs ranked antidepressant recommendations
- highlights avoid/caution options
- gives starting-dose guidance where appropriate
- explains why the recommendation was made
- expresses confidence conservatively

This is the minimum product that can credibly test real usefulness.

---

## 24. Final PRD Summary
This MVP product should feel like a **precision prescribing co-pilot for antidepressant decisions**.

It should be:
- narrow
- useful
- explainable
- clinically plausible
- NHS-aware
- pilotable

The goal is not to impress with technical complexity.
The goal is to create a product that a clinician could realistically use and say:

> This helps me make a better prescribing decision.
