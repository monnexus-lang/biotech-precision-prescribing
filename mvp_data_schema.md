# MVP Data Schema

## 1. Purpose
This document defines the structured data model for the MVP.

Its purpose is to answer:
- what exact patient data does the product need?
- which fields are required vs optional?
- how should the data be structured so the recommendation engine can use it?
- how do we keep the schema clinically useful without making data entry too heavy?

This is the first working data model for the antidepressant prescribing support MVP.
It is not a final interoperability standard or production clinical data specification.
It is the founder-grade schema for the first usable prototype.

---

## 2. Data Design Principles
### Principle 1 — Minimum useful data
Only collect fields that materially improve recommendation quality.

### Principle 2 — Structured over messy
Use structured fields wherever possible so logic is consistent and auditable.

### Principle 3 — Required fields must stay lean
If too many fields are mandatory, real workflow fit collapses.

### Principle 4 — Optional fields should improve, not block
The engine should still function when some deeper context is missing, but should lower confidence appropriately.

### Principle 5 — Schema must map cleanly to logic layers
Every field should serve a clear purpose in:
- safety logic
- metabolism logic
- history logic
- interaction logic
- context logic
- confidence logic

---

## 3. Top-Level Case Object
Each evaluated patient case should be represented as one structured case object.

### Top-level sections
1. case metadata
2. patient demographics
3. current prescribing context
4. antidepressant treatment history
5. pharmacogenomic profile
6. clinical context and comorbidities
7. current medication list
8. organ function / caution flags
9. data completeness / review status

---

## 4. Case Metadata
### Purpose
Administrative and tracking information for the case.

### Fields
- `case_id` — string — required
- `created_at` — datetime/string — required
- `last_updated_at` — datetime/string — optional
- `entered_by_role` — enum — optional
- `site_or_pilot_context` — string — optional
- `case_status` — enum: `draft`, `complete`, `reviewed` — optional

### Notes
These fields are mainly for prototype organization, pilot workflow, and auditability.

---

## 5. Patient Demographics
### Purpose
Core patient factors used in context and dose-sensitivity logic.

### Fields
- `age_years` — integer — required
- `sex` — enum: `female`, `male`, `other`, `prefer_not_to_say`, `unknown` — required if clinically relevant in product logic
- `weight_kg` — number — optional

### Logic use
- age-related caution
- selected clinical fit logic
- dose sensitivity support in limited contexts

### Design note
Do not overload demographics unless the variable materially changes recommendation quality.

---

## 6. Current Prescribing Context
### Purpose
Defines the exact decision moment the engine is supporting.

### Fields
- `prescribing_scenario` — enum — required
  - `first_antidepressant_start`
  - `switch_due_to_non_response`
  - `switch_due_to_partial_response`
  - `switch_due_to_side_effects`
  - `restart_after_previous_use`
  - `other`

- `scenario_notes` — string — optional
- `current_antidepressant_name` — string — optional
- `current_antidepressant_status` — enum — optional
  - `not_on_antidepressant`
  - `currently_on_antidepressant`
  - `recently_stopped`
  - `unknown`

### Logic use
- determines history weighting
- helps classify response vs intolerance pathway
- shapes recommendation framing

---

## 7. Antidepressant Treatment History
### Purpose
Captures the patient’s actual prior treatment experience.
This is one of the highest-value non-genetic data groups.

### Structure
Use a repeatable array/list of treatment history entries.

### Parent field
- `antidepressant_history` — array of objects — optional but strongly preferred

### Each history entry contains
- `medication_name` — string — required within entry
- `medication_class` — string/enum — optional
- `was_taken` — boolean — optional
- `response_outcome` — enum — optional
  - `good_response`
  - `partial_response`
  - `no_response`
  - `unknown`

- `tolerance_outcome` — enum — optional
  - `well_tolerated`
  - `mild_side_effects`
  - `poorly_tolerated`
  - `unknown`

- `stopped_due_to_side_effects` — boolean — optional
- `reason_stopped` — enum — optional
  - `non_response`
  - `partial_response`
  - `side_effects`
  - `completed_course`
  - `other`
  - `unknown`

- `side_effect_notes` — string — optional
- `duration_estimate` — string/enum — optional
- `dose_if_known` — string/number — optional

### Logic use
- prior intolerance hard-downgrade logic
- prior response support logic
- repeated poor-fit logic
- explanation generation
- confidence strengthening when history is complete

---

## 8. Pharmacogenomic Profile
### Purpose
Captures the genetic interpretation inputs used by the MVP engine.

### Design principle
The MVP should use interpreted phenotype-style inputs where possible rather than raw genomic complexity.
That makes the prototype more usable and more logic-ready.

### Fields
- `pgx_data_available` — boolean — required
- `pgx_profile_status` — enum — optional
  - `complete_for_mvp_scope`
  - `partial`
  - `not_available`
  - `unknown`

### Core phenotype fields (examples, final set to be narrowed)
- `cyp2d6_phenotype` — enum — optional
  - `poor_metabolizer`
  - `intermediate_metabolizer`
  - `normal_metabolizer`
  - `rapid_metabolizer`
  - `ultrarapid_metabolizer`
  - `unknown`

- `cyp2c19_phenotype` — enum — optional
  - `poor_metabolizer`
  - `intermediate_metabolizer`
  - `normal_metabolizer`
  - `rapid_metabolizer`
  - `ultrarapid_metabolizer`
  - `unknown`

### Optional future-scope PGx fields
- `other_pgx_marker_flags` — array/string — optional
- `pgx_notes` — string — optional

### Logic use
- metabolism fit
- dose sensitivity logic
- avoid/caution logic
- explanation generation
- confidence adjustment when absent or partial

---

## 9. Clinical Context and Comorbidities
### Purpose
Captures high-value patient context that materially affects recommendation quality or safety.

### Field design approach
Use a combination of structured flags and limited optional notes.
Avoid giant free-text dependence.

### Fields
- `comorbidity_flags` — object or array — optional

Suggested boolean subfields:
- `anxiety_related_features` — boolean — optional
- `cardiovascular_risk_flag` — boolean — optional
- `seizure_risk_flag` — boolean — optional
- `bipolar_screening_concern_flag` — boolean — optional if included carefully
- `sleep_disturbance_flag` — boolean — optional
- `sexual_side_effect_concern_flag` — boolean — optional
- `weight_gain_concern_flag` — boolean — optional
- `sedation_sensitivity_flag` — boolean — optional

- `clinical_context_notes` — string — optional

### Logic use
- clinical fit adjustments
- caution logic
- explanation detail

### Design note
Only include flags that the MVP can actually use meaningfully.
Do not collect clinical decoration with no downstream logic value.

---

## 10. Current Medication List
### Purpose
Captures the active medication environment for interaction and complexity logic.

### Parent field
- `current_medications` — array of objects — required

### Each medication entry contains
- `medication_name` — string — required within entry
- `medication_class` — string — optional
- `is_psychotropic` — boolean — optional
- `interaction_relevance_known` — boolean — optional
- `notes` — string — optional

### Special handling
If no active medications:
- still require the field, but allow empty array

### Logic use
- interaction logic
- caution/avoid logic
- ranking downgrade where burden is high
- explanation generation

---

## 11. Organ Function and Safety-Relevant Flags
### Purpose
Capture a narrow set of safety-relevant factors used for caution and dose-thinking logic.

### Fields
- `liver_impairment_flag` — boolean — optional
- `kidney_impairment_flag` — boolean — optional
- `pregnancy_flag` — boolean — optional if within scope
- `high_falls_risk_flag` — boolean — optional
- `hyponatremia_risk_flag` — boolean — optional if used in logic
- `qt_risk_flag` — boolean — optional if included in logic

### Logic use
- safety caution
- dose caution
- clinical fit ranking adjustments

### Scope caution
Only retain these if the MVP logic explicitly uses them.
Otherwise remove to keep data burden lean.

---

## 12. Side-Effect Sensitivity and Preference Signals
### Purpose
Capture patient-specific concerns that may help differentiate options when clinically appropriate.

### Fields
- `side_effect_priority_flags` — object — optional

Suggested boolean subfields:
- `avoid_sedation_priority`
- `avoid_weight_gain_priority`
- `avoid_sexual_side_effects_priority`
- `avoid_gi_side_effects_priority`

- `adherence_concern_flag` — boolean — optional
- `patient_preference_notes` — string — optional

### Logic use
- ranking differentiation
- explanation generation
- tie-break logic where options are otherwise similar

### Strategic note
These should not overpower safety logic, but can improve recommendation usefulness.

---

## 13. Data Completeness and Review Status
### Purpose
Allow the engine to interpret confidence appropriately.

### Fields
- `history_completeness` — enum — optional
  - `high`
  - `moderate`
  - `low`
  - `unknown`

- `medication_list_completeness` — enum — optional
  - `high`
  - `moderate`
  - `low`
  - `unknown`

- `pgx_completeness` — enum — optional
  - `complete`
  - `partial`
  - `missing`
  - `unknown`

- `manual_reviewer_notes` — string — optional

### Logic use
- confidence scoring
- limited-support warnings
- insufficient-data qualification

---

## 14. Required vs Optional Summary
### Required at minimum
- `case_id`
- `created_at`
- `age_years`
- `prescribing_scenario`
- `pgx_data_available`
- `current_medications` (can be empty array)

### Strongly preferred
- `sex`
- `antidepressant_history`
- `cyp2d6_phenotype` where relevant
- `cyp2c19_phenotype` where relevant
- key comorbidity flags
- current antidepressant status

### Optional but high-value
- weight
- side-effect priority flags
- organ function flags
- more detailed treatment history
- preference notes

### Design rule
The engine should still run in some lower-information cases, but confidence must drop and explanations must state limitations clearly.

---

## 15. Suggested JSON-Like Structure
```json
{
  "case_id": "CASE_001",
  "created_at": "2026-04-18T10:00:00Z",
  "patient_demographics": {
    "age_years": 34,
    "sex": "female",
    "weight_kg": 62
  },
  "current_prescribing_context": {
    "prescribing_scenario": "switch_due_to_side_effects",
    "current_antidepressant_name": "Sertraline",
    "current_antidepressant_status": "currently_on_antidepressant"
  },
  "antidepressant_history": [
    {
      "medication_name": "Sertraline",
      "response_outcome": "partial_response",
      "tolerance_outcome": "poorly_tolerated",
      "stopped_due_to_side_effects": false,
      "reason_stopped": "side_effects",
      "side_effect_notes": "GI upset and insomnia"
    }
  ],
  "pharmacogenomic_profile": {
    "pgx_data_available": true,
    "pgx_profile_status": "complete_for_mvp_scope",
    "cyp2d6_phenotype": "normal_metabolizer",
    "cyp2c19_phenotype": "poor_metabolizer"
  },
  "clinical_context": {
    "comorbidity_flags": {
      "anxiety_related_features": true,
      "sleep_disturbance_flag": true,
      "sedation_sensitivity_flag": true
    }
  },
  "current_medications": [
    {
      "medication_name": "Omeprazole"
    }
  ],
  "organ_function_flags": {
    "liver_impairment_flag": false,
    "kidney_impairment_flag": false
  },
  "side_effect_priority_flags": {
    "avoid_sedation_priority": true,
    "avoid_gi_side_effects_priority": true
  },
  "data_completeness": {
    "history_completeness": "moderate",
    "medication_list_completeness": "high",
    "pgx_completeness": "complete"
  }
}
```

---

## 16. Schema-to-Logic Mapping
### Eligibility/data sufficiency layer uses
- required minimum fields
- completeness flags
- PGx availability

### Hard caution/exclusion layer uses
- prior intolerance history
- major interaction-relevant medication entries
- safety flags
- strong metabolism mismatch

### Dose sensitivity layer uses
- metabolism phenotype
- age
- organ function flags
- prior intolerance patterns

### History logic layer uses
- antidepressant history array
- response/tolerance fields
- reason stopped

### Interaction layer uses
- current medication list
- interaction relevance markers

### Clinical context layer uses
- comorbidity flags
- preference/sensitivity flags
- organ function caution flags

### Confidence layer uses
- completeness fields
- PGx availability
- treatment history depth

---

## 17. Schema Design Risks
### Risk 1 — Too many fields
This will damage workflow fit.

### Risk 2 — Too much free text
This will weaken consistency and make logic less reliable.

### Risk 3 — Collecting data the engine does not use
This creates burden without benefit.

### Risk 4 — Overdependence on PGx availability
The tool should degrade gracefully when genetics are missing, not completely collapse in all cases.

### Risk 5 — Missing structured history
Without good treatment history structure, recommendation quality may drop significantly.

---

## 18. Immediate Next Steps
This schema should now be converted into:

1. final MVP field list for prototype intake form
2. rule tables showing which fields drive which candidate medication adjustments
3. sample populated patient cases
4. prototype recommendation output format
5. validation test cases for incomplete vs complete data scenarios

---

## 19. Final Summary
The MVP data schema should stay lean, structured, and logic-driven.

It should capture just enough information to support:
- safe filtering
- meaningful ranking
- useful explanation
- conservative confidence

That balance is critical.
If the schema is too thin, the recommendations become weak.
If it is too heavy, the product becomes unusable.
