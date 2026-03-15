# Medical Product Strategist Pro

Advanced medical product strategy workflow that translates clinical research into product, regulatory, and commercial decisions.

## Positioning

Medical Product Strategist Pro bridges scientific evidence and healthcare product development. It helps teams move from research findings to product opportunities, regulatory pathways, and commercialization strategy.

## What This Skill Does

- Extracts study facts (PICOS + key results)
- Classifies study design and risk of bias
- Applies GRADE evidence grading
- Interprets statistical results and endpoints
- Maps clinical scenarios and feasibility
- Translates evidence into product opportunities
- Assesses regulatory and commercial pathways
- Outputs a structured report + JSON

## Workflow

Literature Identification  
Study Design Classification  
Risk of Bias Assessment  
Evidence Level (GRADE)  
Statistical Interpretation  
Endpoint Evaluation  
Clinical Significance  
Clinical Scenario Mapping  
Technology Feasibility  
Product Translation  
Regulatory Pathway  
Commercial Value  
Strategic Recommendation

## Evidence Framework

High evidence:
- Meta-analysis
- Large multi-center RCT

Moderate evidence:
- Single RCT
- Prospective cohort studies

Low evidence:
- Observational or retrospective studies

Very low evidence:
- Case series
- Expert opinions

## Output

1. Strategic Analysis Report  
2. Structured JSON (schema in `SKILL.md`)

## Use Cases

1. Healthtech startups: Evaluate whether research can become a viable product  
2. Medical AI teams: Assess evidence behind diagnostic or therapeutic algorithms  
3. Med-device PMs: Translate research into product concepts and roadmaps  
4. Healthcare investors: Estimate commercial potential of early research  
5. Academic researchers: Assess translational potential of findings

## Installation

### Codex

Create a local skill folder and copy:
- `SKILL.md`
- `agents/openai.yaml`

Then restart Codex.

### OpenClaw (manual)

Copy files to:
- `~/.openclaw/skills/medical-product-strategist-pro/`

Then refresh OpenClaw skills.

## Usage Example

```
$medical-product-strategist-pro
Analyze the following study:
Title: AI-based retinal screening improves early detection of diabetic retinopathy
Study design: randomized trial
Sample size: 1200
Comparator: ophthalmologist screening
Outcomes: sensitivity, specificity, early detection rate
Safety: no adverse events reported
```

## Limitations

This skill does not replace regulatory consulting or clinical trial design. It provides structured early-stage analysis based on available study descriptions.

## Roadmap

- Automated literature retrieval (e.g., PubMed integration)
- Real-time market data lookup
- Clinical trial design assistance
- Multi-agent medical innovation workflows

## Contributing

1. Open an issue with suggestions or corrections
2. Fork and submit a PR
3. For large changes, discuss in an issue first
