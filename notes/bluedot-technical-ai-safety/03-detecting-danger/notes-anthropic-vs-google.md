# Responsible Scaling Policies (RSP) - Comparing Anthropic vs Google 

## Summary via Gpt-Oss-20B using Jan locally
When asking Claude to summarize the Anthropic docs, it warned me that "I'm made by Anthropic" so I decided to try a different model locally using Jan. See [setup tips for Jan](running-models-locally-with-jan.md) 

**1. Limits**  
a. *Current Anthropic*: The RSP v3.4 lists three dangerous capability thresholds—autonomous chemical/biological weapon design, large‑scale autonomous R&D acceleration, and deceptive alignment that undermines human control.  Crossing any threshold requires a full safety case before further scaling; otherwise development is paused.  
b. *Current Google*: The Frontier Safety Framework v2.0 defines Critical Capability Levels (CCLs) for misuse (CBRN, cyber, ML‑R&D) and deceptive alignment.  Models reaching a CCL must not be deployed until mitigations meet the required level, with exceeding limits triggering a pause in training or deployment.

**2. Protections**  
a. *Current Anthropic*: Mitigations are layered—security safeguards (access controls, red‑teaming), deployment safeguards (usage‑policy enforcement, jailbreak monitoring), and alignment safeguards (automated reasoning monitoring).  All new models must be evaluated against these thresholds before release.  
b. *Current Google*: For each CCL the framework prescribes security mitigations aligned with RAND levels, deployment safeguards (policy enforcement, red‑teaming), and alignment safeguards (chain‑of‑thought monitoring).  Models that cross a CCL undergo external review by independent experts prior to deployment.

**3. Evaluation**  
a. *Current Anthropic*: Early warning evaluations trigger when capabilities approach an alert threshold; internal reviews are followed by external reviewers within 7 days, with risk reports published every 3–6 months detailing assessments and mitigations.  
b. *Current Google*: The framework mandates early warning evaluations with defined thresholds for each CCL; the DeepMind AGI Safety Council reviews models approaching a threshold and can pause training or deployment until safeguards are adequate. External reviewers assess mitigation claims against evidence.

**4. Response**  
a. *Current Anthropic*: If a dangerous capability exceeds its limit and protections cannot be quickly strengthened, the Responsible Scaling Officer must pause further development until mitigations reach required levels; models that exceed limits receive heightened caution and deployment is halted.  
b. *Current Google*: Models crossing a CCL are treated with heightened caution; training or deployment is paused until safeguards meet the required level, and any dangerous capability beyond its limit triggers an immediate halt in further development.

**5. Accountability**  
a. *Current Anthropic*: Governance flows from RSO → CEO → Board and LTBT; risk reports (unredacted for ≥200 employees) and external review findings are publicly disclosed with a changelog, and non‑compliance reporting is protected from retaliation.  
b. *Current Google*: The policy requires governance by the DeepMind AGI Safety Council, Trust & Compliance Council, and other corporate bodies; all risk assessments, mitigation plans, and external reviews are publicly disclosed at a high level, with changes logged in a changelog and reviewers able to critique the framework itself.

### Further condensed
**Similarities (across the five qualities)**  
| Quality | Both frameworks share… |
|---------|------------------------|
| **Limits** | Each sets concrete “dangerous‑capability” thresholds that, if crossed, trigger a pause in scaling or deployment.  Anthropic calls them *Capability Thresholds*; Google calls them *Critical Capability Levels (CCLs)*. |
| **Protections** | Both prescribe layered safeguards—security controls, deployment safeguards, and alignment safeguards—and require external review before any model that reaches a threshold can be released. |
| **Evaluation** | Each mandates early‑warning evaluations with defined alert thresholds; when a threshold is approached an internal review is triggered and independent experts are invited to assess the evidence. |
| **Response** | If a dangerous capability exceeds its limit and mitigations cannot be quickly strengthened, both organizations pause further development until safeguards reach the required level and treat exceeding models with heightened caution. |
| **Accountability** | Governance flows through a senior‑level officer (Anthropic’s RSO; Google’s DeepMind AGI Safety Council) to executive leadership, with risk reports made available internally and externally, a public changelog, and protected non‑compliance reporting. |

---

**Differences**

| Quality | Anthropic | Google |
|---------|-----------|--------|
| **Limits** | Three specific thresholds (chemical/biological weapons, autonomous R&D acceleration, deceptive alignment).  The policy explicitly lists the exact capabilities that trigger a pause. | CCLs are grouped by risk domain (CBRN, cyber, ML‑R&D, deceptive alignment) and are defined more generically; the framework focuses on “critical” levels rather than enumerating every capability. |
| **Protections** | Requires *unredacted* risk reports for ≥200 employees and a detailed internal review process that includes bug‑bounty programs and usage‑policy enforcement. | Emphasizes alignment safeguards such as automated chain‑of‑thought monitoring; security mitigations are aligned with RAND levels but the framework is less prescriptive about specific controls. |
| **Evaluation** | Uses an explicit “early warning evaluation” procedure with a 7‑day window for external reviewers and publishes risk reports every 3–6 months. | Relies on the DeepMind AGI Safety Council’s review; the timeline for external review is not fixed in the same way, and the framework places more emphasis on periodic reviews rather than a strict cadence. |
| **Response** | The policy states that the Responsible Scaling Officer must *pause further development* if mitigations cannot be quickly improved—this pause is an explicit procedural requirement. | Google’s language is slightly softer: “training or deployment is paused until safeguards meet the required level,” but it does not explicitly name a dedicated officer responsible for the decision. |
| **Accountability** | Detailed internal governance chain (RSO → CEO → Board & LTBT) and a public changelog; non‑compliance reporting is protected from retaliation. | Governance is through corporate bodies (AGI Safety Council, Trust & Compliance Council); external reviewers can critique the framework itself but there is less emphasis on an explicit internal escalation path for non‑compliance. |

---

**Stylistic observations**

*Anthropic’s Responsible Scaling Policy*  
- **Length & Detail:** The document is extensive—over 900 KB of text, with many appendices and a comprehensive changelog.  It reads like a living policy that evolves over time.  
- **Internal‑oriented language:** Heavy use of internal roles (RSO, LTBT) and detailed procedural steps for reviews, approvals, and reporting.  
- **Redaction emphasis:** Explicitly requires unredacted reports for a large employee cohort and minimal redactions for others; the policy is very explicit about what must be disclosed.

*Google’s Frontier Safety Framework*  
- **Concise & framework‑oriented:** The document is shorter (≈450 KB) and presents a high‑level structure of CCLs, mitigations, and governance bodies.  
- **External review focus:** Emphasizes external reviewers and the DeepMind AGI Safety Council; less detail on internal procedural steps.  
- **Risk‑model language:** Uses terms like “critical capability levels” and RAND security levels, giving a more abstract, risk‑model feel rather than a step‑by‑step policy.

In short, both organizations share a common safety architecture—thresholds, layered mitigations, early warning, pause on exceedance, and accountability—but Anthropic’s document is longer, more procedural, and internally focused, whereas Google’s framework is shorter, more abstract, and places greater emphasis on external review bodies.