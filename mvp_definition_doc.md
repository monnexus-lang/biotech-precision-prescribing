# MVP Definition Doc

## 1. Purpose of This MVP
This document defines the smallest version of the product that is genuinely useful, clinically relevant, and strategically intelligent.

The purpose of the MVP is **not** to prove that we can build sophisticated AI.
The purpose is to prove that we can solve one real prescribing problem in a way that is:
- useful to clinicians
- credible in an NHS-aware setting
- testable with real metrics
- realistic to validate
- narrow enough to execute properly

The MVP must be small enough to build and test, but strong enough to matter.

---

## 2. MVP Focus
### Selected first wedge
**Antidepressant selection and dose support**

### Initial product scope
A clinician-facing decision support tool that helps guide antidepressant choice and dosing for a patient by combining:
- pharmacogenomic data
- core clinical data
- medication history
- selected safety and interaction signals

### What the MVP is trying to improve
The first medication choice or early medication adjustment decision in antidepressant prescribing, where trial-and-error, side effects, and delays are common.

---

## 3. The Exact Clinical Moment We Are Targeting
The MVP should support a very specific moment in care.

### Primary target moment
A clinician is choosing an antidepressant for a patient starting treatment or changing treatment after poor response / intolerance.

### This means the tool is used when the clinician asks:
- Which antidepressant is most appropriate for this patient?
- Which options should be avoided or deprioritized?
- Is there any reason to adjust the starting dose?
- Are there metabolism or interaction risks that should change the choice?

### We are not initially trying to solve
- full psychiatric treatment planning
- diagnosis
- psychotherapy matching
- suicide risk prediction
- all mental health medication management
- broad multi-condition medication optimization

This is a **prescribing decision support wedge**, not a full psychiatry platform.

---

## 4. Primary User
### Core user
A prescribing clinician involved in antidepressant decisions.

Most likely early user groups:
- psychiatrist
- GP with prescribing responsibility
- specialist mental health prescriber
- clinical pharmacist supporting prescribing

### User reality
This user:
- is time-constrained
- does not want a long report
- needs a clear, clinically grounded answer
- must retain final decision authority
- will distrust black-box output without explanation

---

## 5. User Problem Statement
Today, antidepressant prescribing is often slow, iterative, and frustrating because clinicians must balance:
- variable patient response
- side-effect risk
- drug interactions
- prior medication history
- incomplete patient-specific biological insight

This leads to:
- slow time to effective treatment
- avoidable medication switching
- poor tolerance and discontinuation
- repeated appointments and clinician burden
- poor patient experience

The MVP exists to reduce avoidable trial-and-error in this decision.

---

## 6. Core Job To Be Done
> Help the clinician choose a safer, more suitable antidepressant and starting dose for a specific patient, using patient-specific genetic and clinical context.

That is the job.
Anything outside that is secondary for the MVP.

---

## 7. MVP Product Inputs
The MVP should only require the minimum input set needed to generate a credible recommendation.

### Required inputs
- patient age
- sex where relevant
- current medication list
- key comorbidities
- treatment history with prior antidepressants
- reason for switch if available (non-response / side effects / partial response)
- pharmacogenomic markers relevant to antidepressant metabolism and response

### Helpful but optional inputs
- weight where clinically relevant
- liver / kidney status where relevant
- symptom severity baseline if available
- known side-effect sensitivities
- adherence concerns if available

### Important product rule
The MVP should not depend on an unrealistic data burden.
If the required inputs are too hard to gather in routine care, the MVP becomes operationally weak.

---

## 8. MVP Product Outputs
The MVP output should be simple, clinically useful, and fast to read.

### Core output structure
**1. Recommended option(s)**
- top 1 to 3 antidepressant options, ranked

**2. Options to avoid / use cautiously**
- drugs flagged based on metabolism, interactions, prior intolerance, or other relevant factors

**3. Suggested starting dose guidance**
- standard or adjusted starting recommendation where justified

**4. Key explanation**
- short rationale explaining the recommendation in clinician-friendly language

**5. Risk flags**
- interaction issues
- metabolism concerns
- safety cautions

**6. Confidence level**
- high / moderate / low confidence or equivalent conservative expression

### Example output style
- Recommended: Drug A
- Consider: Drug B
- Avoid / use caution: Drug C
- Starting dose: X mg
- Rationale: reduced metabolism risk / prior intolerance to similar class / interaction profile / better fit with current clinical context
- Confidence: Moderate

---

## 9. What the MVP Must Not Become
The MVP must not become:
- a research dashboard
- a giant genomic interpretation screen
- a black-box recommendation engine with no rationale
- a full mental health care management platform
- a product with dozens of inputs and low usability
- a system that implies autonomous prescribing authority

This must feel like a **high-value prescribing co-pilot**, not a science project.

---

## 10. Product Design Principles
### A. Recommendation first
The first thing the user sees should be the recommendation.

### B. Explanation immediately visible
Trust requires a concise rationale next to the recommendation.

### C. Fast read time
The user should understand the output in seconds.

### D. Conservative tone
The system should assist, not overclaim.

### E. Clinician control preserved
The final choice remains with the clinician.

### F. NHS workflow awareness
The product must work in constrained, real-world care settings.

---

## 11. Underlying Logic Layer
The MVP does not need the world’s most advanced model on day one.
It needs a defensible recommendation engine.

### Likely early intelligence stack
- evidence-based rules layer
- pharmacogenomic interpretation layer
- interaction / contraindication logic
- recommendation ranking logic
- optional early predictive scoring where justified

### Strategic point
A hybrid approach may be smarter initially than relying purely on a complex black-box model.

Why:
- easier to explain
- easier to validate
- more clinically credible early
- lower implementation risk

The MVP should optimize for trust and usefulness before technical elegance.

---

## 12. Primary MVP Workflow
### Step 1
Patient clinical and genetic information is available or entered.

### Step 2
The system processes:
- relevant pharmacogenomic profile
- prior response/tolerance history
- interaction burden
- dosing implications
- basic patient context

### Step 3
The clinician receives:
- ranked treatment recommendation
- avoid/caution flags
- starting dose guidance
- concise rationale
- confidence level

### Step 4
The clinician uses the recommendation as decision support, not as an automatic directive.

---

## 13. MVP Success Criteria
The MVP is successful if clinicians say:
- this is understandable
- this is useful
- this saves thinking time or reduces uncertainty
- this fits the prescribing moment
- this would influence my decision in appropriate cases

### Operational success criteria
- output is produced quickly
- data entry burden is manageable
- rationale is understandable
- recommendations are clinically plausible

### Strategic success criteria
- enough value exists to justify pilot testing
- enough trust exists to continue evidence generation
- product can be positioned credibly for NHS-aware adoption

---

## 14. Clinical Metrics to Measure
### Early product / pilot metrics
- clinician-rated usefulness
- clinician trust score
- recommendation acceptance rate
- time required to interpret output
- rate of workflow completion

### Early clinical outcome metrics
- medication switching reduction
- adverse-effect related discontinuation reduction
- time to effective treatment
- improved early treatment fit

### Future stronger outcome metrics
- response rate improvement
- remission-related outcomes where feasible
- reduction in repeated prescribing cycles
- resource utilization improvements

---

## 15. NHS-Relevant MVP Framing
For NHS adoption thinking, the MVP should be framed as helping with:
- safer prescribing
- fewer failed medication cycles
- reduced unnecessary switching
- better use of clinician time
- more consistent decision support

### Important NHS rule
The MVP must show not only technical intelligence, but workflow and operational realism.

An NHS-facing product that is “accurate” but hard to use will still fail.

---

## 16. Likely MVP Deployment Format
### Most realistic early form
A decision support software prototype used in a limited pilot context.

Possible formats:
- standalone clinician-facing web tool for pilot use
- embedded report-style interface in a controlled workflow
- clinical decision summary generated from structured inputs

### Best early choice
A lightweight clinician-facing interface is likely best for testing usability before full system integration.

---

## 17. Pilot Concept
### Early pilot concept
Test the MVP in a controlled clinical or research-linked setting where antidepressant prescribing decisions are already occurring.

### Pilot questions
- do clinicians find the recommendations credible?
- does it fit into workflow?
- does it influence decisions appropriately?
- does it appear to reduce mismatch or uncertainty?
- what evidence is needed before broader use?

### Pilot posture
Pilot first for:
- usefulness
- plausibility
- trust
- workflow fit

Not for giant claims.

---

## 18. Risks Specific to This MVP
### A. Signal complexity
Antidepressant response is influenced by many non-genetic variables.

### B. Overclaim risk
The product must not imply deterministic prediction of mental health outcomes.

### C. Workflow risk
If data collection is too heavy, use will drop.

### D. Trust risk
If the recommendation feels opaque or simplistic, clinicians will reject it.

### E. Validation risk
Demonstrating meaningful clinical improvement may take time.

---

## 19. MVP Boundaries
### The MVP will do
- support antidepressant selection and starting-dose thinking
- use genetics plus basic clinical context
- present ranked recommendations with rationale
- flag avoid / caution options

### The MVP will not do
- diagnose depression
- choose psychotherapy
- manage all psychiatric drugs
- make autonomous prescribing decisions
- promise guaranteed response prediction

This boundary discipline is essential.

---

## 20. Strategic Why Behind This MVP
This MVP is the right first product because it:
- aligns tightly with the company thesis
- addresses a visible and painful prescribing problem
- has strong NHS relevance
- creates a credible precision-prescribing identity
- is narrow enough to prototype without losing strategic ambition
- can become the entry point into a broader platform later

---

## 21. Immediate Build Priorities
The next layer under this document should define:

1. exact antidepressant classes / scope
2. exact pharmacogenomic markers included first
3. exact recommendation logic format
4. exact user interface structure
5. exact pilot user journey
6. exact evidence sources and validation plan

---

## 22. Final MVP Definition
The MVP is a clinician-facing antidepressant prescribing decision support tool that uses pharmacogenomic and core clinical data to recommend the most suitable medication options, flag risks, and guide starting-dose decisions in a way that is explainable, fast to interpret, and realistic for NHS-aware clinical use.
