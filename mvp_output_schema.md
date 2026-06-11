# MVP Output Schema

## 1. Purpose
This document defines the structured output format for the MVP recommendation engine.

Its purpose is to answer:
- what exactly should the engine return?
- how should recommendations, cautions, explanations, and confidence be structured?
- how do we make outputs usable for clinicians, auditable for validation, and stable for future product development?

This is the target shape of the engine’s output for the antidepressant prescribing support MVP.
It is not a final interoperability standard.
It is the founder-grade output contract for the first prototype.

---

## 2. Output Design Principles
### Principle 1 — Recommendation first
The output must surface the main answer immediately.

### Principle 2 — Explanation attached
Every important recommendation or caution should carry a concise reason.

### Principle 3 — Safety visible
Avoid and caution signals must be impossible to miss.

### Principle 4 — Confidence must be honest
The engine should communicate support level conservatively.

### Principle 5 — Structured enough for logic, readable enough for clinicians
The schema should work for both machine handling and human interpretation.

---

## 3. Top-Level Output Object
Each evaluated case should produce one structured output object.

### Top-level sections
1. output metadata
2. case linkage
3. recommendation summary
4. ranked candidate list
5. avoid / caution list
6. dose guidance
7. key driver summary
8. confidence summary
9. data limitation summary
10. audit / trace section

---

## 4. Output Metadata
### Purpose
Administrative and versioning information for the output.

### Fields
- `output_id` — string — required
- `generated_at` — datetime/string — required
- `engine_version` — string — required
- `schema_version` — string — required
- `recommendation_status` — enum — required
  - `full_recommendation`
  - `limited_support_recommendation`
  - `insufficient_data`

### Notes
This section supports traceability, pilot reporting, and future iteration control.

---

## 5. Case Linkage
### Purpose
Link the output back to the evaluated patient case.

### Fields
- `case_id` — string — required
- `case_status_at_run` — enum — optional
- `site_or_pilot_context` — string — optional

---

## 6. Recommendation Summary
### Purpose
Provide the high-level answer clinicians need first.

### Fields
- `primary_recommendation` — object — required unless insufficient data
- `secondary_recommendations` — array of objects — optional
- `recommendation_tier_summary` — object — optional

### Primary recommendation object
- `medication_name` — string — required
- `recommendation_tier` — enum: `recommend` — required
- `rank_position` — integer — required
- `short_rationale` — string — required
- `clinical_fit_label` — enum — optional
  - `best_current_fit`
  - `good_fit`
  - `usable_with_caution`

### Secondary recommendation object
- `medication_name` — string — required
- `recommendation_tier` — enum: `consider` — required
- `rank_position` — integer — required
- `short_rationale` — string — required

### Design rule
The summary should usually contain 1 primary recommendation and 1–2 secondary options.
Avoid overwhelming the user with long ranked lists in the visible summary.

---

## 7. Ranked Candidate List
### Purpose
Provide the full structured ranking for internal logic, expanded view, and pilot analysis.

### Parent field
- `ranked_candidates` — array of candidate objects — required unless insufficient data

### Each candidate object contains
- `medication_name` — string — required
- `rank_position` — integer — required
- `recommendation_tier` — enum — required
  - `recommend`
  - `consider`
  - `avoid`
  - `caution`

- `overall_fit_label` — enum — optional
  - `strong_fit`
  - `moderate_fit`
  - `mixed_fit`
  - `poor_fit`

- `short_rationale` — string — required
- `reason_labels_positive` — array of strings — optional
- `reason_labels_negative` — array of strings — optional
- `hard_downgrade_applied` — boolean — required
- `hard_downgrade_reason` — string — optional
- `dose_guidance_label` — enum — optional
  - `standard_start`
  - `consider_lower_start`
  - `use_caution_with_starting_dose`
  - `no_specific_dose_adjustment_output`

### Logic use
This section makes the engine output auditable and supports validation on a candidate-by-candidate basis.

---

## 8. Avoid / Caution List
### Purpose
Surface medications that should be clearly deprioritized or flagged.

### Parent field
- `avoid_caution_list` — array of objects — required, may be empty

### Each entry contains
- `medication_name` — string — required
- `flag_type` — enum — required
  - `avoid`
  - `strong_caution`
  - `caution`

- `primary_reason_label` — string — required
- `reason_detail` — string — required
- `severity_label` — enum — optional
  - `high`
  - `moderate`
  - `limited`

### Example primary reason labels
- `prior_intolerance`
- `interaction_concern`
- `metabolism_mismatch`
- `safety_concern`
- `poor_prior_fit`
- `dose_sensitivity_concern`

### Design rule
This list should be concise and action-oriented.

---

## 9. Dose Guidance Section
### Purpose
Provide conservative starting-dose support where justified.

### Fields
- `dose_guidance` — object — required unless insufficient data

### Dose guidance object
- `dose_guidance_status` — enum — required
  - `standard_start_supported`
  - `lower_start_considered`
  - `caution_on_standard_start`
  - `insufficient_support_for_dose_guidance`

- `dose_guidance_summary` — string — required
- `dose_guidance_drivers` — array of strings — optional
- `applies_to_medications` — array of strings — optional

### Design caution
The MVP should avoid fake dose precision.
It should guide dose thinking conservatively, not output unsupported exact dosing rules unless explicitly defensible in scope.

---

## 10. Key Driver Summary
### Purpose
Explain the main factors that drove the output.

### Fields
- `key_driver_summary` — object — required unless insufficient data

### Key driver object
- `primary_positive_drivers` — array of strings — optional
- `primary_negative_drivers` — array of strings — optional
- `history_drivers` — array of strings — optional
- `interaction_drivers` — array of strings — optional
- `clinical_context_drivers` — array of strings — optional
- `summary_statement` — string — required

### Example summary statement
“Ranking favored options with better metabolism fit, fewer interaction concerns, and no prior intolerance history, while downgrading options associated with previous poor tolerance.”

---

## 11. Confidence Summary
### Purpose
Communicate how strong or limited the recommendation support is.

### Fields
- `confidence_summary` — object — required

### Confidence object
- `confidence_level` — enum — required
  - `higher_support`
  - `moderate_support`
  - `limited_support`

- `confidence_reason` — string — required
- `confidence_limitations` — array of strings — optional

### Example confidence reasons
- “Recommendation support is moderate because pharmacogenomic data is available, but prior treatment history is incomplete.”
- “Support is limited because key medication history and genetic inputs are missing.”

### Design rule
Confidence should reflect uncertainty honestly rather than offering misleading precision.

---

## 12. Data Limitation Summary
### Purpose
Make missing or weak data explicit.

### Fields
- `data_limitations` — object — required

### Data limitations object
- `missing_required_elements` — array of strings — optional
- `missing_preferred_elements` — array of strings — optional
- `limitation_impact_statement` — string — required
- `insufficient_data_flag` — boolean — required

### Example impact statement
“Recommendation confidence is reduced because prior antidepressant response history is limited and PGx profile is partial.”

---

## 13. Audit / Trace Section
### Purpose
Support explainability, validation, and debugging without exposing raw internal scoring to clinicians by default.

### Fields
- `audit_trace` — object — optional for UI, recommended for internal use

### Audit trace object
- `candidate_logic_profiles` — array of objects — optional
- `hard_downgrade_events` — array of objects — optional
- `logic_layers_triggered` — array of strings — optional
- `explanation_template_version` — string — optional

### Candidate logic profile structure
- `medication_name` — string
- `safety_fit` — enum: `positive`, `neutral`, `negative`
- `metabolism_fit` — enum: `positive`, `neutral`, `negative`
- `history_fit` — enum: `positive`, `neutral`, `negative`
- `interaction_fit` — enum: `positive`, `neutral`, `negative`
- `clinical_context_fit` — enum: `positive`, `neutral`, `negative`
- `confidence_contribution` — enum: `strong`, `moderate`, `weak`

### Strategic note
This section is crucial for validation and clinician review, even if mostly hidden in the main UX.

---

## 14. Insufficient Data Output Mode
### Purpose
Define what the engine returns when it cannot safely produce a robust recommendation.

### Required behavior
If minimum safe logic threshold is not met, the engine should not force a strong recommendation.

### Output structure in this mode
- `recommendation_status = insufficient_data`
- no primary recommendation required
- `confidence_level = limited_support`
- clear limitation statement required
- suggestions for what data is missing may be included

### Optional field
- `recommended_next_data_needed` — array of strings — optional

### Example
“Robust recommendation not generated because current medication list and antidepressant response history are incomplete.”

---

## 15. Recommended Visible UI Output Order
When shown to the clinician, the structured output should appear in this order:

1. primary recommendation
2. secondary options
3. avoid / caution section
4. dose guidance note
5. short explanation summary
6. confidence statement
7. expandable details

This keeps the most actionable information first.

---

## 16. Suggested JSON-Like Structure
```json
{
  "output_id": "OUT_001",
  "generated_at": "2026-04-18T10:30:00Z",
  "engine_version": "v0.1",
  "schema_version": "v0.1",
  "recommendation_status": "full_recommendation",
  "case_id": "CASE_001",
  "recommendation_summary": {
    "primary_recommendation": {
      "medication_name": "Medication_A",
      "recommendation_tier": "recommend",
      "rank_position": 1,
      "short_rationale": "Better metabolism fit and no prior intolerance signal."
    },
    "secondary_recommendations": [
      {
        "medication_name": "Medication_B",
        "recommendation_tier": "consider",
        "rank_position": 2,
        "short_rationale": "Reasonable alternative with acceptable fit but slightly higher caution burden."
      }
    ]
  },
  "ranked_candidates": [
    {
      "medication_name": "Medication_A",
      "rank_position": 1,
      "recommendation_tier": "recommend",
      "overall_fit_label": "strong_fit",
      "short_rationale": "Better metabolism fit and cleaner interaction profile.",
      "reason_labels_positive": ["better metabolism fit", "cleaner interaction profile"],
      "reason_labels_negative": [],
      "hard_downgrade_applied": false,
      "dose_guidance_label": "consider_lower_start"
    },
    {
      "medication_name": "Medication_C",
      "rank_position": 3,
      "recommendation_tier": "avoid",
      "overall_fit_label": "poor_fit",
      "short_rationale": "Downgraded due to prior intolerance and interaction concern.",
      "reason_labels_positive": [],
      "reason_labels_negative": ["prior intolerance", "interaction concern"],
      "hard_downgrade_applied": true,
      "hard_downgrade_reason": "prior_intolerance"
    }
  ],
  "avoid_caution_list": [
    {
      "medication_name": "Medication_C",
      "flag_type": "avoid",
      "primary_reason_label": "prior_intolerance",
      "reason_detail": "Previously poorly tolerated and less suitable in current medication context.",
      "severity_label": "high"
    }
  ],
  "dose_guidance": {
    "dose_guidance_status": "lower_start_considered",
    "dose_guidance_summary": "Consider a lower starting-dose approach due to metabolism-related sensitivity signals.",
    "dose_guidance_drivers": ["metabolism phenotype", "prior intolerance sensitivity"]
  },
  "key_driver_summary": {
    "primary_positive_drivers": ["better metabolism fit", "no prior intolerance"],
    "primary_negative_drivers": ["interaction concern for lower-ranked options"],
    "summary_statement": "Ranking favored options with better metabolism fit and fewer caution signals."
  },
  "confidence_summary": {
    "confidence_level": "moderate_support",
    "confidence_reason": "Moderate support due to available PGx data and usable history, with some incomplete contextual information."
  },
  "data_limitations": {
    "missing_preferred_elements": ["weight_kg"],
    "limitation_impact_statement": "Recommendation remains usable, but confidence is modestly limited by incomplete context.",
    "insufficient_data_flag": false
  }
}
```

---

## 17. Output-to-UI Mapping
### Primary card uses
- `primary_recommendation`
- `dose_guidance`
- `confidence_summary`

### Secondary options card uses
- `secondary_recommendations`

### Avoid/caution card uses
- `avoid_caution_list`

### Explanation panel uses
- `key_driver_summary`
- selected candidate rationale fields

### Expanded review view uses
- `ranked_candidates`
- `audit_trace`
- `data_limitations`

---

## 18. Output Design Risks
### Risk 1 — Too much output clutter
This will hurt workflow and readability.

### Risk 2 — Too little explanation
This will hurt trust.

### Risk 3 — Fake ranking precision
This will make the system feel overconfident.

### Risk 4 — Hidden limitations
This will damage credibility.

### Risk 5 — No internal traceability
This will weaken validation and iteration.

---

## 19. Immediate Next Steps
This output schema should now be converted into:

1. sample patient case outputs
2. UI layout blocks
3. explanation template library
4. confidence generation rules
5. validation review sheets using output fields

---

## 20. Final Summary
The MVP output schema should make the engine’s recommendation:
- clear
- explainable
- safety-aware
- confidence-calibrated
- auditable

If the data schema defines what goes in, this output schema defines what useful clinical value comes out.
