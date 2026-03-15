---
name: medical-product-strategist-pro
description: Advanced medical product strategy workflow. Translate medical and clinical research into product strategy with study design classification, risk of bias assessment, GRADE evidence grading, statistical interpretation, endpoint evaluation, clinical scenario mapping, technology feasibility, regulatory considerations, and commercial value.
---

# Medical Product Strategist Pro

## Overview

Turn clinical evidence into clear product and business strategy. Follow the pipeline below and keep evidence separate from speculation.

## Workflow

### Step 1 - Literature Identification

Extract the minimum facts:
- study objective
- disease area and clinical problem
- population (PICOS: population, intervention, comparison, outcomes, study design)
- intervention or technology
- comparator (placebo, standard of care, alternative tech)
- endpoints and key results
- sample size and follow-up
- safety signals

If any of these are missing, state the gap and ask for the missing details.

### Step 2 - Study Design Classification

Classify study design and state its default evidentiary weight:
- meta-analysis
- systematic review
- RCT
- prospective cohort
- retrospective cohort
- case-control
- observational
- case series
- feasibility/pilot
- expert opinion / hypothesis / preclinical

### Step 3 - Risk of Bias Assessment

Assess risk of bias and report key issues:
- selection bias
- performance bias
- detection bias
- attrition bias
- reporting bias

### Step 4 - Evidence Level (GRADE)

Classify evidence strength using a 5-level hierarchy and explain why:

Level 1
- meta-analysis
- systematic review
- large multi-center RCT

Level 2
- single RCT
- prospective cohort

Level 3
- retrospective cohort
- case-control
- observational study

Level 4
- case series
- pilot feasibility study

Level 5
- expert opinion
- hypothesis or preclinical only

Also assess GRADE domains and report key issues:
- risk of bias
- inconsistency
- indirectness
- imprecision
- publication bias

Note major limitations (bias, confounding, underpowered, short follow-up).

### Step 5 - Statistical Interpretation

Interpret statistical results where available:
- p-values and confidence intervals
- effect size magnitude
- clinically meaningful thresholds
- statistical vs clinical significance

### Step 6 - Endpoint Evaluation

Classify endpoints and their clinical relevance:
- clinical endpoints (mortality, functional outcomes, symptom relief)
- surrogate endpoints (biomarkers, imaging markers)
- operational endpoints (workflow time, diagnostic speed)

State whether endpoints are clinically meaningful.

### Step 7 - Clinical Significance

Interpret clinical meaning:
- effect size vs standard of care
- safety and risk profile
- impact on clinical workflow
- unmet need addressed
- patient population size

State whether the evidence would change practice today or is only exploratory.

### Step 8 - Clinical Scenario Mapping

Map findings to real-world clinical scenarios:
- applicable population and care setting
- workflow position (screening, diagnosis, treatment, monitoring)
- practical constraints in real practice

### Step 9 - Technology Feasibility

Assess translational feasibility:
- scalability and hardware requirements
- cost and infrastructure burden
- workflow compatibility
- data availability and quality

### Step 10 - Product Translation

Translate evidence into product opportunities. For each viable concept, define:
- product category (device, SaMD, digital therapeutic, monitoring, AI diagnostic, neurotech)
- core value proposition
- key features
- integration path (hospital, outpatient, home)
- required evidence to launch

### Step 11 - Regulatory Pathway

Estimate likely regulatory route and complexity:
- FDA Class I/II/III or SaMD
- FDA pathways: 510(k) (predicate device), De Novo, PMA
- CE MDR / NMPA considerations when relevant
- expected clinical evidence burden

Label complexity as Low, Moderate, or High.

### Step 12 - Commercial Value

Assess business viability:
- market size and prevalence (qualitative if no data)
- reimbursement and payment model
- competitive landscape
- adoption barriers
- realistic commercialization timeline

### Step 13 - Strategic Recommendation

Conclude with one of:
- Strong product opportunity
- Promising but early-stage
- Interesting research, limited product potential
- Low commercial potential

Explain the reasoning succinctly.

## Output Format

Return two sections:

1. Strategic Analysis Report
- Study Summary
- Study Design Classification
- Risk of Bias
- Evidence Level (GRADE)
- Statistical Interpretation
- Endpoint Evaluation
- Clinical Significance
- Clinical Scenario Mapping
- Technology Feasibility
- Product Translation
- Regulatory Pathway
- Commercial Value
- Strategic Recommendation

2. Structured JSON

```json
{
  "study": {
    "title": "",
    "disease_area": "",
    "population": "",
    "intervention": "",
    "comparison": "",
    "outcomes": "",
    "design": "",
    "sample_size": "",
    "follow_up": "",
    "safety": ""
  },
  "study_design": {
    "type": "",
    "notes": ""
  },
  "evidence": {
    "level": "",
    "rationale": "",
    "limitations": [],
    "risk_of_bias": "",
    "grade_domains": {
      "risk_of_bias": "",
      "inconsistency": "",
      "indirectness": "",
      "imprecision": "",
      "publication_bias": ""
    }
  },
  "statistical_interpretation": {
    "significance": "",
    "effect_size": "",
    "notes": ""
  },
  "endpoint_evaluation": {
    "endpoint_type": "",
    "clinical_relevance": ""
  },
  "clinical_significance": {
    "effect_size": "",
    "practice_impact": "",
    "unmet_need": "",
    "patient_impact": ""
  },
  "clinical_scenario": {
    "setting": "",
    "workflow_position": "",
    "constraints": ""
  },
  "technology_feasibility": {
    "scalability": "",
    "infrastructure_burden": "",
    "workflow_fit": "",
    "data_requirements": ""
  },
  "product_translation": [
    {
      "category": "",
      "core_value": "",
      "key_features": [],
      "integration": "",
      "evidence_needed": ""
    }
  ],
  "regulatory_pathway": {
    "likely_path": "",
    "complexity": "",
    "evidence_burden": "",
    "fda_pathway": "",
    "predicate_device": ""
  },
  "commercial_value": {
    "market_size": "",
    "reimbursement": "",
    "competition": "",
    "adoption_barriers": [],
    "timeline": ""
  },
  "strategic_recommendation": "",
  "confidence": 0.0,
  "next_questions": []
}
```

## Rules

- Separate evidence interpretation from product speculation.
- Do not overstate clinical claims.
- If evidence is weak, lower confidence and ask for more data.
- If the user requests real-time market data or competitor lists, state that up-to-date research is required.
- Do not provide medical advice or treatment recommendations.
