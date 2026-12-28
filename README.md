# STRIDE Risk Assessment | Cedar Retail

A hands-on cybersecurity portfolio project applying STRIDE to a fictional UK e-commerce organisation. The goal is to identify security threats, assess business impact and recommend controls using a documented system model.

## Scenario & scope

Cedar Retail's public storefront connects to restricted authentication, order and stock services, an external hosted payment provider, separate customer and employee records, internal administration and centralised security monitoring. Employees use company-managed computers on the internal network only.

## Method

1. Define the scope, assets and assumptions.
2. Model the platform via a system architecture diagram and Level 1 DFD.
3. Apply the six STRIDE categories and link each representative scenario to data flows.
4. Score likelihood × impact on a qualitative 1–5 scale.
5. Recommend controls, proposed owners, validation checks and mitigations.
6. Evaluate the method's strengths and limitations and record follow-up review.

## Architecture

![Logical architecture](diagrams/system-architecture.png)

## Data flow diagram

![Simplified Level 1 DFD](diagrams/simplified-dfd.png)

The simplified diagram is designed for a Level 3 cybersecurity audience. The [detailed model](diagrams/level1-dfd.png) is retained as an optional technical reference.

The [flow key](diagrams/data-flow-key.csv) maps flows F1–F15 to the information exchanged.

## Findings

| Category | Score | Rating |
|---|---:|---|
| Spoofing | 15 | High |
| Tampering | 8 | Medium |
| Repudiation | 8 | Medium |
| Information Disclosure | 15 | High |
| Denial of Service | 20 | Critical |
| Elevation of Privilege | 15 | High |

![Risk matrix](assessments/risk-matrix.png)

DDoS had the highest numerical risk. Elevation of Privilege was chosen as a foundational mitigation priority because excess access can enable further attacks; DDoS protection should proceed urgently in parallel. All scores are scenario-based estimates rather than measured probabilities.

## Evidence and deliverables

- [Full assessment report](report/Cedar_Retail_STRIDE_Threat_Model_Report.pdf)
- [Editable threat register (CSV)](assessments/threat-register.csv)
- [Mitigation plan and verification checks](recommendations/mitigation-plan.md)
- [Editable architecture (SVG)](diagrams/system-architecture.svg)
- [Simplified DFD (PNG)](diagrams/simplified-dfd.png)
- [Detailed DFD (SVG)](diagrams/level1-dfd.svg) and [Graphviz source (DOT)](diagrams/level1-dfd.dot)
- [Data flow key (CSV)](diagrams/data-flow-key.csv)
- [Risk matrix (SVG)](assessments/risk-matrix.svg)

## Skills demonstrated

Threat modelling, data-flow and trust-boundary analysis, STRIDE, qualitative risk assessment, access control (MFA/RBAC/least privilege), payment integration security, defence in depth, SIEM monitoring and security reporting.

## Limitations

This is a fictional educational exercise, not a real audit, penetration test or evidence of implemented controls. The architecture is proposed and the likelihood/impact scores depend on assumptions. Six representative scenarios were scored; further review is necessary for complete coverage and validated residual risk.

## References

- [Microsoft Learn – Getting started with the Threat Modeling Tool](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-getting-started)
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
