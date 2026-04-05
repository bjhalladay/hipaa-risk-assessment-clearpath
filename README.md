# HIPAA Risk Assessment & Security Program – ClearPath Health Services

**Client:** ClearPath Health Services (fictional healthcare provider — bootcamp scenario)
**Deliverables:** HIPAA risk assessment, NIST CSF gap analysis, written security policies
**Role:** Junior security analyst / GRC author
**Regulatory focus:** HIPAA Security Rule, HIPAA Privacy Rule, NIST Cybersecurity Framework

---

## Summary

This project is a three-part compliance and risk deliverable I produced for a fictional healthcare client, ClearPath Health Services, as part of my cybersecurity bootcamp. The goal was to assess ClearPath's security posture against HIPAA's Security Rule and the NIST Cybersecurity Framework, document the gaps, and write the foundational security policies the organization needed to start closing those gaps.

Healthcare security is a specific discipline — the controls, terminology, and risk language are different from generic IT security. This project was my first end-to-end GRC (governance, risk, and compliance) deliverable and gave me hands-on practice with the documents a real healthcare security program depends on.

## Deliverables

1. **[HIPAA Risk Assessment](./docs/HIPAA_Risk_Assessment_ClearPath.md)** – Asset inventory, threat identification, likelihood/impact ratings, and residual risk for all systems handling electronic protected health information (ePHI).
2. **[NIST CSF Gap Analysis](./docs/NIST_CSF_Gap_Analysis_ClearPath.md)** – Current-state vs target-state mapping across the five NIST CSF functions (Identify, Protect, Detect, Respond, Recover).
3. **[Written Security Policies](./docs/Security_Policies_ClearPath.md)** – Foundational policy set covering access control, incident response, acceptable use, and data handling.

## Tools & Skills

- **Frameworks:** HIPAA Security Rule, HIPAA Privacy Rule, NIST Cybersecurity Framework (CSF) 1.1/2.0
- **Risk methodology:** Qualitative risk scoring (likelihood × impact), residual risk calculation
- **GRC writing:** Policy authoring, control mapping, gap analysis
- **Healthcare-specific concerns:** ePHI handling, Business Associate Agreements (BAAs), Breach Notification Rule

## Process

1. **Asset discovery** – Identified systems, applications, and workflows that create, receive, maintain, or transmit ePHI.
2. **Threat identification** – Catalogued realistic threats to each asset (ransomware, insider threat, lost devices, phishing).
3. **Risk scoring** – Rated likelihood and impact for each threat/asset pair; produced a heat map.
4. **Gap analysis** – Mapped existing controls to NIST CSF subcategories; identified the biggest gaps.
5. **Policy drafting** – Wrote the foundational policies ClearPath would need to begin closing the highest-priority gaps.
6. **Prioritized remediation roadmap** – Recommended sequencing for which controls to implement first, weighing risk reduction against implementation cost.

## Key Takeaways

- HIPAA is as much a documentation regime as a technical one — you cannot prove compliance if it is not written down.
- The NIST CSF is a great bridge between a technical team and a compliance team because it speaks both languages.
- Writing a policy that is both enforceable and readable is harder than it looks.

## Resume-Ready Bullet

Produced a complete HIPAA compliance package for a fictional healthcare client, including a risk assessment, NIST CSF gap analysis, and written security policies — mapping identified risks to the HIPAA Security Rule and recommending a prioritized remediation roadmap.

---

*This is a bootcamp deliverable based on a fictional healthcare client. It is not real patient data and not actual legal or compliance advice.*
