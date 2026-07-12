# NordTech GmbH — GRC Risk Assessment & Controls Package

A worked example of an information-security risk assessment for a small SaaS company,
with each top risk mapped to reducing controls in both **ISO/IEC 27001:2022 Annex A**
and **NIST Cybersecurity Framework (CSF) 2.0**.

## Context

NordTech GmbH is a 30-person SaaS company in Berlin selling an online booking tool.
It stores customer names, emails, and payment details, runs on cloud servers (AWS),
and its staff work in a hybrid setup. Its key assets are the customer database, the
application source code, and employee HR records.

## Contents

| File | Description |
|------|-------------|
| `risk_register.csv` | The full risk register with control mappings (machine-readable) |
| `NordTech_GRC_Risk_Assessment_with_Controls.xlsx` | The same register, formatted for viewing/editing |
| `README.md` | This file |

## Method

1. **Identify assets** — the things worth protecting (customer database, source code, HR data, etc.).
2. **Identify threats** — a realistic bad event per asset (ransomware, phishing, misconfiguration…).
3. **Score risk** — `Risk = Likelihood (1–5) × Impact (1–5)`.
4. **Prioritise** — sort by score and focus on the highest (here, the top 6, scores 12–20).
5. **Map controls** — for each top risk, name the control(s) that reduce its likelihood and/or
   impact, and cite the corresponding framework reference so it is auditable.

Controls are chosen against the *threat*, not the asset. Each row typically pairs a
**preventive** control (lowers likelihood) with a **recovery/detective** control (lowers impact).

## Top 6 risks and controls

| ID | Threat | Control | ISO 27001:2022 | NIST CSF 2.0 |
|----|--------|---------|----------------|--------------|
| R1 | Ransomware | Offline/immutable backups + endpoint protection (EDR); test restores | A.8.13, A.8.7 | PR.DS-11, DE.CM-09, RC.RP-01 |
| R2 | Phishing | Security-awareness training + phishing simulations + MFA | A.6.3, A.8.5, A.5.17 | PR.AT-01, PR.AA-03, PR.AA-05 |
| R12 | Business Email Compromise | Email auth (SPF/DKIM/DMARC) + out-of-band payment verification + MFA + training | A.5.14, A.8.5, A.6.3 | PR.AT-01, PR.AA-03, PR.DS-02 |
| R3 | Misconfiguration | Cloud config review/hardening (CSPM) + least-privilege access | A.8.9, A.5.23, A.8.3 | PR.PS-01, PR.AA-05, DE.CM-09 |
| R5 | Unencrypted laptop | Full-disk encryption + MDM + remote wipe | A.8.24, A.8.1, A.7.9 | PR.DS-01, PR.PS-01 |
| R6 | DDoS | DDoS protection/CDN + WAF + capacity monitoring | A.8.6, A.8.20, A.8.16 | PR.IR-01, PR.IR-04, DE.CM-01 |

The two frameworks describe the same controls from different angles: ISO points to a
specific control in its 93-control catalog, while NIST frames the security *outcome*
(Protect, Detect, Recover). That is why one row can cite both.

## Frameworks

- **ISO/IEC 27001:2022 Annex A** — 93 controls in four themes: Organizational (A.5),
  People (A.6), Physical (A.7), Technological (A.8). Companion guidance: ISO/IEC 27002:2022.
- **NIST CSF 2.0** — free from NIST; organized by Functions (Govern, Identify, Protect,
  Detect, Respond, Recover) and Categories/Subcategories.

## Disclaimer

This is an educational example, not certified security advice. Control selections are
illustrative and should be validated against your own environment before use.
